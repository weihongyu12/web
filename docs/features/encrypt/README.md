---
description: 敏感数据 AES 双向加密传输方案，涵盖数据分类识别、表现层脱敏处理与纵深防御安全策略
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 敏感数据加密

对敏感数据采用 AES 加密传输，支持前端到后端、后端到前端的双向加密通信，避免数据在传输链路中被明文暴露。

:::warning
AES 加密传输属于**纵深防御**，应优先使用 HTTPS，本方案不替代 TLS。
:::

## 敏感数据治理与识别

实施加密前需先梳理系统内的敏感数据，过程分为“数据分类与发现”与“表现层脱敏”两部分。

### 1. 敏感数据的分类与特征

敏感数据指一旦泄露可能对个人或企业造成危害的信息，通常分为三大类，并针对其特征采用不同的识别策略：

| 数据类别 | 具体字段示例 | 识别策略推荐 |
|---|---|---|
| **个人身份信息** | 身份证号、手机号、邮箱、家庭住址、姓名 | 格式固定，优先使用**正则表达式**进行自动化值匹配 |
| **金融与交易信息** | 银行卡号、账户余额、交易流水、薪资 | 部分格式固定（如银行卡号可用正则），其余依赖**手动字段标记** |
| **认证与凭据信息** | 登录密码、支付密码、API Key、JWT Token | 具有明确的语义特征，优先通过**字段名（Key）匹配**或手动标记 |

### 2. 自动化识别与手动标记的结合

实际项目中推荐将“正则值检测”与“字段字典映射”结合，定位复杂业务对象中的敏感数据，避免“一刀切”全量加密带来的性能开销。

```ts
// 正则匹配规则（PII 及标准格式）
const sensitivePatterns = {
  idCard: /^[1-9]\d{5}(18|19|20)\d{2}((0[1-9])|(1[0-2]))(([0-2][1-9])|10|20|30|31)\d{3}[0-9Xx]$/,
  phone: /^1[3-9]\d{9}$/,
  bankCard: /^\d{13,19}$/,
  email: /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/,
};

// 业务字段字典（无固定格式的敏感信息）
const sensitiveFields = new Set([
  'user.address',
  'payment.balance',
  'auth.password',
  'auth.apiKey',
]);

/**
 * 判断字段是否敏感
 * 依据：字段路径是否在敏感字典中、键名是否包含敏感词、值是否匹配敏感格式正则
 */
export const isSensitiveData = (fieldPath: string, value: unknown): boolean => {
  // 检查是否在手动配置的字典中
  if (sensitiveFields.has(fieldPath)) return true;

  // 检查键名是否包含敏感词 (如 password, secret)
  if (/(password|pwd|secret|token)/i.test(fieldPath)) return true;

  // 检查字符串值是否匹配正则特征
  if (typeof value === 'string') {
    return Object.values(sensitivePatterns).some((pattern) => pattern.test(value));
  }

  return false;
};
```

### 3. 表现层：数据脱敏处理

非网络传输场景（如日志打印、页面只读展示）通过数据脱敏（Masking）保护隐私：

```typescript
/**
 * 身份证号脱敏：保留前6位和后4位，中间用*替换
 * 示例：110101199001011234 -> 110101********1234
 */
export const maskIdCard = (idCard: string): string => {
  if (!idCard || idCard.length !== 18) return idCard;
  return idCard.replace(/(\d{6})\d{8}(\d{4})/, '$1********$2');
};

/**
 * 手机号脱敏：保留前3位和后4位，中间4位用*替换
 * 示例：13800138000 -> 138****8000
 */
export const maskPhone = (phone: string): string => {
  if (!phone || phone.length !== 11) return phone;
  return phone.replace(/(\d{3})\d{4}(\d{4})/, '$1****$2');
};

/**
 * 银行卡号脱敏：只保留后4位，其余位每4位用*分隔
 * 示例：6225880123456789 -> **** **** **** 6789
 */
export const maskBankCard = (cardNumber: string): string => {
  if (!cardNumber) return cardNumber;
  const lastFour = cardNumber.slice(-4);
  const maskedLength = Math.max(0, cardNumber.length - 4);
  const maskedGroups = Math.ceil(maskedLength / 4);
  return `${'**** '.repeat(maskedGroups)}${lastFour}`;
};

/**
 * 邮箱脱敏：保留第一个字符和域名，用户名其余部分用*替换
 * 示例：zhangsan@example.com -> z*******@example.com
 */
export const maskEmail = (email: string): string => {
  if (!email || !email.includes('@')) return email;
  const [username, domain] = email.split('@');
  if (username.length <= 1) return email;
  return `${username[0]}${'*'.repeat(username.length - 1)}@${domain}`;
};

/**
 * 姓名脱敏：保留姓氏，名字部分用*替换
 * 示例：张三 -> 张*，李四五 -> 李**
 */
export const maskName = (name: string): string => {
  if (!name || name.length <= 1) return name;
  return `${name[0]}${'*'.repeat(name.length - 1)}`;
};
```

## 传输层：双向混合加密架构

采用基于 RSA-OAEP (2048) 与 AES-GCM (256) 的混合加密方案：

- **非对称加密 (RSA-OAEP)：** 仅用于加密一次性随机生成的对称密钥，解决密钥分发问题。
- **对称加密 (AES-GCM)：** 用于加密实际业务数据，加解密性能高，并通过 Auth Tag 提供**完整性校验**。

### 核心前端代码实现

```typescript
export interface EncryptedPayload {
  encryptedAesKey: string; // Base64 编码的、经 RSA 加密的 AES 密钥
  encryptedData: string; // Base64 编码的、经 AES-GCM 加密的 [密文 + 16字节 Tag]
  iv: string; // Base64 编码的 12 字节初始化向量
}

// Base64 编解码工具

export const arrayBufferToBase64 = (buffer: ArrayBuffer): string => {
  const bytes = new Uint8Array(buffer);
  const chunkSize = 0x8000;
  let binary = '';
  for (let i = 0; i < bytes.length; i += chunkSize) {
    binary += String.fromCharCode(...bytes.subarray(i, i + chunkSize));
  }
  return btoa(binary);
};

export const base64ToArrayBuffer = (base64: string): ArrayBuffer => {
  const binary = atob(base64);
  const bytes = new Uint8Array(binary.length);
  for (let i = 0; i < binary.length; i += 1) {
    bytes[i] = binary.charCodeAt(i);
  }
  return bytes.buffer;
};

// 密钥处理

// 1. 导入服务端 RSA 公钥 (用于前端 -> 后端加密)
export const importServerPublicKey = async (
  pemHeaderExcludedBase64: string,
): Promise<CryptoKey> => {
  const binaryKey = base64ToArrayBuffer(pemHeaderExcludedBase64);
  return crypto.subtle.importKey(
    'spki',
    binaryKey,
    { name: 'RSA-OAEP', hash: 'SHA-256' },
    false,
    ['encrypt'],
  );
};

// 2. 生成客户端自有的 RSA 密钥对 (用于后端 -> 前端加密)
export const generateClientKeyPair = async (): Promise<CryptoKeyPair> => (
  crypto.subtle.generateKey(
    {
      name: 'RSA-OAEP',
      modulusLength: 2048,
      publicExponent: new Uint8Array([1, 0, 1]),
      hash: 'SHA-256',
    },
    true,
    ['encrypt', 'decrypt'],
  )
);

// 提取客户端公钥为 Base64
export const exportClientPublicKey = async (publicKey: CryptoKey): Promise<string> => {
  const exported = await crypto.subtle.exportKey('spki', publicKey);
  return arrayBufferToBase64(exported);
};

// 核心加解密

// 3. 前端 -> 后端：加密业务数据
export const encryptForServer = async (
  data: Record<string, unknown>,
  serverPublicKey: CryptoKey,
): Promise<EncryptedPayload> => {
  // a. 随机生成 256 位 AES-GCM 密钥
  const aesKey = await crypto.subtle.generateKey(
    { name: 'AES-GCM', length: 256 },
    true,
    ['encrypt', 'decrypt'],
  );

  // b. 使用服务端的 RSA 公钥加密该 AES 密钥的 Raw 字节
  const rawAesKey = await crypto.subtle.exportKey('raw', aesKey);
  const encryptedAesKey = await crypto.subtle.encrypt(
    { name: 'RSA-OAEP' },
    serverPublicKey,
    rawAesKey,
  );

  // c. 使用 AES-GCM 加密业务数据 (Web Crypto 会自动在密文后追加 16 字节的 Tag)
  const iv = crypto.getRandomValues(new Uint8Array(12));
  const encodedData = new TextEncoder().encode(JSON.stringify(data));
  const encryptedDataAndTag = await crypto.subtle.encrypt(
    { name: 'AES-GCM', iv },
    aesKey,
    encodedData,
  );

  return {
    encryptedAesKey: arrayBufferToBase64(encryptedAesKey),
    encryptedData: arrayBufferToBase64(encryptedDataAndTag),
    iv: arrayBufferToBase64(iv),
  };
};

// 4. 后端 -> 前端：解密服务端返回的数据
export const decryptFromServer = async (
  payload: EncryptedPayload,
  clientPrivateKey: CryptoKey,
): Promise<unknown> => {
  // a. 使用客户端私钥解密出对称 AES 密钥
  const encryptedAesKeyBuf = base64ToArrayBuffer(payload.encryptedAesKey);
  const rawAesKey = await crypto.subtle.decrypt(
    { name: 'RSA-OAEP' },
    clientPrivateKey,
    encryptedAesKeyBuf,
  );

  // b. 导入对称密钥
  const aesKey = await crypto.subtle.importKey(
    'raw',
    rawAesKey,
    { name: 'AES-GCM' },
    false,
    ['decrypt'],
  );

  // c. 解密含有 16 字节尾随 Tag 的混合数据
  const ivBuf = base64ToArrayBuffer(payload.iv);
  const encryptedDataAndTagBuf = base64ToArrayBuffer(payload.encryptedData);

  const decryptedBuf = await crypto.subtle.decrypt(
    { name: 'AES-GCM', iv: ivBuf },
    aesKey,
    encryptedDataAndTagBuf,
  );

  return JSON.parse(new TextDecoder().decode(decryptedBuf));
};
```

### 前端到后端加密

前端生成随机 AES 密钥加密敏感数据，然后使用服务端公钥加密 AES 密钥，服务端接收后用私钥解密得到 AES 密钥，再用此密钥解密业务数据。

适用于前端向后端提交登录凭据、支付密码等场景，每次请求生成一次性的随机 AES 密钥。

```mermaid
sequenceDiagram
    participant 前端
    participant 后端

    前端->>后端: 1. 请求服务端 RSA 公钥
    后端-->>前端: 2. 返回 RSA 公钥 (SERVER_PUBLIC_KEY)
    前端->>前端: 3. 随机生成 32 字节 AES 密钥 (CLIENT_AES_KEY)
    前端->>前端: 4. 使用 CLIENT_AES_KEY + IV 对数据进行 AES-GCM 加密，产生 [密文 + 16字节 Tag]
    前端->>前端: 5. 使用 SERVER_PUBLIC_KEY (OAEP/SHA-256) 加密 CLIENT_AES_KEY
    前端->>后端: 6. 发送加密后的 AES 密钥 + 混合密文 [密文 + Tag] + IV
    后端->>后端: 7. 用服务端 RSA 私钥解密获取 CLIENT_AES_KEY
    后端->>后端: 8. 分离混合密文，提取密文与 16 字节 Tag
    后端->>后端: 9. 传入 Tag、IV，使用 CLIENT_AES_KEY 完成 GCM 解密及校验
```

#### 前端实现

```ts
import { importServerPublicKey, encryptForServer } from '@/utils/crypto';

export const submitSensitiveData = async (userData: Record<string, unknown>) => {
  try {
    // 1. 获取服务端公钥
    const response = await fetch('/api/server-public-key');
    const { publicKey } = await response.json();

    // 2. 导入公钥并执行混合加密
    const serverPubKey = await importServerPublicKey(publicKey);
    const encryptedBody = await encryptForServer(userData, serverPubKey);

    // 3. 发送加密数据给后端
    const submitRes = await fetch('/api/user/profile', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(encryptedBody),
    });

    return await submitRes.json();
  } catch (error) {
    console.error('提交加密数据失败:', error);
    throw error;
  }
};
```

#### 后端实现

<Tabs>
<TabItem value="nestjs" label="NestJS" default>
<Tabs>
<TabItem value="controller" label="Controller">

```typescript
import {
  Controller,
  Post,
  Get,
  Body,
  Headers,
  BadRequestException,
  InternalServerErrorException,
} from '@nestjs/common';
import { EncryptionService } from './encryption.service';

@Controller('api')
export class EncryptionController {
  constructor(private readonly encryptionService: EncryptionService) {}

  @Get('server-public-key')
  getServerPublicKey() {
    return { publicKey: this.encryptionService.getServerPublicKey() };
  }

  @Post('secure-data')
  receiveEncryptedData(
    @Body() body: { encryptedAesKey: string; encryptedData: string; iv: string },
  ) {
    try {
      const { encryptedAesKey, encryptedData, iv } = body;
      const businessData = this.encryptionService.decryptClientData(
        encryptedAesKey,
        encryptedData,
        iv,
      );

      return { success: true, message: '数据接收成功', data: businessData };
    } catch {
      throw new BadRequestException('数据解密失败');
    }
  }

  @Post('encrypted-response')
  sendEncryptedData(@Headers('x-client-public-key') clientPublicKey: string) {
    if (!clientPublicKey) {
      throw new BadRequestException('缺少客户端公钥');
    }

    try {
      const responseData = {
        message: '这是来自服务器的敏感数据',
        timestamp: new Date().toISOString(),
        userInfo: { id: 123, role: 'admin' },
      };

      const encryptedResponse = this.encryptionService.encryptDataForClient(
        responseData,
        clientPublicKey,
      );
      return encryptedResponse;
    } catch {
      throw new InternalServerErrorException('服务器加密失败');
    }
  }
}
```

</TabItem>
<TabItem value="service" label="Service">

```typescript
import { Injectable } from '@nestjs/common';
import * as crypto from 'crypto';

@Injectable()
export class EncryptionService {
  private readonly serverKeyPair: { privateKey: string; publicKey: string };

  constructor() {
    this.serverKeyPair = crypto.generateKeyPairSync('rsa', {
      modulusLength: 2048,
      publicKeyEncoding: { type: 'spki', format: 'pem' },
      privateKeyEncoding: { type: 'pkcs8', format: 'pem' },
    });
  }

  public getServerPublicKey(): string {
    // 过滤 PEM 证书头尾及换行符，输出干净的 Base64 供前端加载
    return this.serverKeyPair.publicKey.replace(
      /-----BEGIN PUBLIC KEY-----|\n|\r|-----END PUBLIC KEY-----/g,
      '',
    );
  }

  // 1. 解密前端发来的数据
  public decryptClientData(
    encryptedAesKey: string,
    encryptedData: string,
    iv: string,
  ): unknown {
    try {
      // a. 解密一次性 AES 密钥（OAEP/SHA-256，Node 会将 MGF1 哈希与 oaepHash 保持一致）
      const decryptedAesKey = crypto.privateDecrypt(
        {
          key: this.serverKeyPair.privateKey,
          padding: crypto.constants.RSA_PKCS1_OAEP_PADDING,
          oaepHash: 'sha256',
        },
        Buffer.from(encryptedAesKey, 'base64'),
      );

      // b. 分离前端发来的混合密文 [密文 (前) + 16 字节 Tag (后)]
      const combinedBuffer = Buffer.from(encryptedData, 'base64');
      if (combinedBuffer.length < 16) {
        throw new Error('Invalid ciphertext');
      }

      const ciphertext = combinedBuffer.subarray(0, combinedBuffer.length - 16);
      const tag = combinedBuffer.subarray(combinedBuffer.length - 16);

      // c. 执行解密并设置 Auth Tag 进行完整性校验
      const decipher = crypto.createDecipheriv(
        'aes-256-gcm',
        decryptedAesKey,
        Buffer.from(iv, 'base64'),
      );
      decipher.setAuthTag(tag);

      const decrypted = Buffer.concat([
        decipher.update(ciphertext),
        decipher.final(),
      ]);

      return JSON.parse(decrypted.toString('utf8'));
    } catch (error) {
      const message = error instanceof Error ? error.message : String(error);
      throw new Error(`数据完整性校验失败或解密失败: ${message}`);
    }
  }

  // 2. 加密返回给前端的数据
  public encryptDataForClient(
    data: Record<string, unknown>,
    clientPublicKeyBase64: string,
  ): Record<string, string> {
    try {
      // 重新拼装标准的 SPKI PEM 格式以供 Node 导入客户端公钥
      const formattedKey = clientPublicKeyBase64.match(/.{1,64}/g)?.join('\n') || '';
      const pemKey = `-----BEGIN PUBLIC KEY-----\n${formattedKey}\n-----END PUBLIC KEY-----`;
      const clientPublicKey = crypto.createPublicKey(pemKey);

      // a. 生成对称 AES 密钥
      const aesKey = crypto.randomBytes(32);
      const iv = crypto.randomBytes(12);

      // b. 使用客户端 RSA 公钥加密对称密钥
      const encryptedAesKey = crypto.publicEncrypt(
        {
          key: clientPublicKey,
          padding: crypto.constants.RSA_PKCS1_OAEP_PADDING,
          oaepHash: 'sha256',
        },
        aesKey,
      );

      // c. AES-GCM 加密业务数据
      const cipher = crypto.createCipheriv('aes-256-gcm', aesKey, iv);
      const ciphertext = Buffer.concat([
        cipher.update(JSON.stringify(data), 'utf8'),
        cipher.final(),
      ]);
      const tag = cipher.getAuthTag();

      // d. 拼接 [密文 + Tag] 合包发送，使其匹配前端 Web Crypto 解密规范
      const combinedData = Buffer.concat([ciphertext, tag]);

      return {
        encryptedAesKey: encryptedAesKey.toString('base64'),
        encryptedData: combinedData.toString('base64'),
        iv: iv.toString('base64'),
      };
    } catch (error) {
      const message = error instanceof Error ? error.message : String(error);
      throw new Error(`响应数据加密失败: ${message}`);
    }
  }
}
```

</TabItem>
<TabItem value="module" label="Module">

```typescript
import { Module } from '@nestjs/common';
import { EncryptionController } from './encryption.controller';
import { EncryptionService } from './encryption.service';

@Module({
  controllers: [EncryptionController],
  providers: [EncryptionService],
  exports: [EncryptionService],
})
export class EncryptionModule {}
```

</TabItem>
</Tabs>
</TabItem>

<TabItem value="springboot" label="Spring Boot">
<Tabs>
<TabItem value="controller" label="Controller">

```java
package com.example.encryption.controller;

import com.example.encryption.service.EncryptionService;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.time.Instant;
import java.util.HashMap;
import java.util.Map;

/**
 * 加密通信控制器
 * 提供服务端公钥查询、前端加密数据解密、响应数据加密等能力。
 */
@Slf4j
@RestController
@RequiredArgsConstructor
@RequestMapping("/api")
public class EncryptionController {

    private final EncryptionService encryptionService;

    /**
     * 获取服务端 RSA 公钥（Base64 格式）
     *
     * @return 包含公钥的响应
     */
    @GetMapping("/server-public-key")
    public ResponseEntity<Map<String, String>> getServerPublicKey() {
        String publicKey = encryptionService.getServerPublicKey();
        Map<String, String> result = new HashMap<>(1);
        result.put("publicKey", publicKey);
        return ResponseEntity.ok(result);
    }

    /**
     * 接收前端加密数据并解密
     *
     * @param request 包含密文、AES 密钥密文、IV 的请求体
     * @return 解密后的业务数据响应
     */
    @PostMapping("/secure-data")
    public ResponseEntity<Map<String, Object>> receiveEncryptedData(
            @RequestBody Map<String, String> request) {
        try {
            String encryptedAesKey = request.get("encryptedAesKey");
            String encryptedData = request.get("encryptedData");
            String iv = request.get("iv");

            Object businessData = encryptionService.decryptClientData(
                    encryptedAesKey, encryptedData, iv);

            Map<String, Object> result = new HashMap<>(3);
            result.put("success", Boolean.TRUE);
            result.put("message", "数据接收成功");
            result.put("data", businessData);
            return ResponseEntity.ok(result);
        } catch (Exception e) {
            log.error("数据解密失败", e);
            Map<String, Object> result = new HashMap<>(2);
            result.put("success", Boolean.FALSE);
            result.put("message", "数据解密失败");
            return ResponseEntity.badRequest().body(result);
        }
    }

    /**
     * 加密响应数据返回给前端
     *
     * @param clientPublicKey 前端客户端公钥
     * @return 加密后的响应数据
     */
    @PostMapping("/encrypted-response")
    public ResponseEntity<Map<String, String>> sendEncryptedData(
            @RequestHeader("X-Client-Public-Key") String clientPublicKey) {
        try {
            if (clientPublicKey == null || clientPublicKey.isEmpty()) {
                Map<String, String> result = new HashMap<>(1);
                result.put("error", "缺少客户端公钥");
                return ResponseEntity.badRequest().body(result);
            }

            Map<String, Object> responseData = new HashMap<>(3);
            responseData.put("message", "这是来自服务器的敏感数据");
            responseData.put("timestamp", Instant.now().toString());
            Map<String, Object> userInfo = new HashMap<>(2);
            userInfo.put("id", 123);
            userInfo.put("role", "admin");
            responseData.put("userInfo", userInfo);

            Map<String, String> encryptedResponse =
                    encryptionService.encryptDataForClient(responseData, clientPublicKey);
            return ResponseEntity.ok(encryptedResponse);
        } catch (Exception e) {
            log.error("服务器加密失败", e);
            Map<String, String> result = new HashMap<>(1);
            result.put("error", "服务器加密失败");
            return ResponseEntity.internalServerError().body(result);
        }
    }
}
```

</TabItem>
<TabItem value="service" label="Service">

```java
package com.example.encryption.service;

import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import javax.crypto.Cipher;
import javax.crypto.KeyGenerator;
import javax.crypto.SecretKey;
import javax.crypto.spec.GCMParameterSpec;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.security.*;
import java.security.spec.MGF1ParameterSpec;
import java.security.spec.OAEPParameterSpec;
import java.security.spec.PSource;
import java.security.spec.X509EncodedKeySpec;
import java.util.Base64;
import java.util.HashMap;
import java.util.Map;

/**
 * 加密服务
 * 提供基于 RSA-OAEP/SHA-256 与 AES-GCM 的混合加密能力。
 */
@Slf4j
@Service
public class EncryptionService {

    private static final int RSA_KEY_SIZE = 2048;
    private static final int AES_KEY_SIZE = 256;
    private static final int GCM_IV_LEN = 12;
    private static final int GCM_TAG_BITS = 128;
    private static final String RSA_ALGORITHM = "RSA";
    private static final String AES_GCM_ALGORITHM = "AES/GCM/NoPadding";
    private static final String RSA_OAEP_TRANSFORMATION = "RSA/ECB/OAEPPadding";

    private final KeyPair serverKeyPair;
    private final ObjectMapper objectMapper;
    private final SecureRandom secureRandom;

    public EncryptionService() {
        try {
            KeyPairGenerator keyGen = KeyPairGenerator.getInstance(RSA_ALGORITHM);
            keyGen.initialize(RSA_KEY_SIZE);
            this.serverKeyPair = keyGen.generateKeyPair();
            this.objectMapper = new ObjectMapper();
            this.secureRandom = new SecureRandom();
        } catch (GeneralSecurityException e) {
            throw new RuntimeException("初始化 RSA 密钥对失败", e);
        }
    }

    /**
     * 获取服务端 RSA 公钥（Base64 编码）
     *
     * @return Base64 格式的公钥字符串
     */
    public String getServerPublicKey() {
        return Base64.getEncoder().encodeToString(serverKeyPair.getPublic().getEncoded());
    }

    /**
     * 解密前端上传的混合密文
     *
     * @param encryptedAesKey RSA 加密后的 AES 密钥（Base64）
     * @param encryptedData   AES-GCM 加密后的混合密文（Base64）
     * @param iv              初始化向量（Base64）
     * @return 解密后的业务数据对象
     */
    public Object decryptClientData(String encryptedAesKey, String encryptedData, String iv) {
        try {
            byte[] encryptedKeyBytes = Base64.getDecoder().decode(encryptedAesKey);
            Cipher rsaCipher = Cipher.getInstance(RSA_OAEP_TRANSFORMATION);
            OAEPParameterSpec oaepSpec = new OAEPParameterSpec(
                    "SHA-256", "MGF1",
                    MGF1ParameterSpec.SHA256,
                    PSource.PSpecified.DEFAULT);
            rsaCipher.init(Cipher.DECRYPT_MODE, serverKeyPair.getPrivate(), oaepSpec);
            byte[] aesKeyBytes = rsaCipher.doFinal(encryptedKeyBytes);

            SecretKey aesKey = new SecretKeySpec(aesKeyBytes, "AES");
            byte[] ivBytes = Base64.getDecoder().decode(iv);
            byte[] combinedDataBytes = Base64.getDecoder().decode(encryptedData);

            Cipher aesCipher = Cipher.getInstance(AES_GCM_ALGORITHM);
            GCMParameterSpec gcmSpec = new GCMParameterSpec(GCM_TAG_BITS, ivBytes);
            aesCipher.init(Cipher.DECRYPT_MODE, aesKey, gcmSpec);

            byte[] decryptedBytes = aesCipher.doFinal(combinedDataBytes);
            String json = new String(decryptedBytes, StandardCharsets.UTF_8);

            return objectMapper.readValue(json, Object.class);
        } catch (GeneralSecurityException e) {
            log.error("数据完整性校验失败或解密失败", e);
            throw new RuntimeException("数据完整性校验失败或解密失败", e);
        } catch (Exception e) {
            log.error("解密过程发生异常", e);
            throw new RuntimeException("解密过程发生异常", e);
        }
    }

    /**
     * 加密服务端响应数据
     *
     * @param data            需要加密的业务数据
     * @param clientPublicKey 客户端 RSA 公钥（Base64 编码）
     * @return 加密后的响应数据（包含 encryptedAesKey、encryptedData、iv）
     */
    public Map<String, String> encryptDataForClient(Object data, String clientPublicKey) {
        try {
            byte[] publicKeyBytes = Base64.getDecoder().decode(clientPublicKey);
            X509EncodedKeySpec keySpec = new X509EncodedKeySpec(publicKeyBytes);
            KeyFactory keyFactory = KeyFactory.getInstance(RSA_ALGORITHM);
            PublicKey clientRsaPublicKey = keyFactory.generatePublic(keySpec);

            KeyGenerator keyGen = KeyGenerator.getInstance("AES");
            keyGen.init(AES_KEY_SIZE, secureRandom);
            SecretKey aesKey = keyGen.generateKey();

            Cipher rsaCipher = Cipher.getInstance(RSA_OAEP_TRANSFORMATION);
            OAEPParameterSpec oaepSpec = new OAEPParameterSpec(
                    "SHA-256", "MGF1",
                    MGF1ParameterSpec.SHA256,
                    PSource.PSpecified.DEFAULT);
            rsaCipher.init(Cipher.ENCRYPT_MODE, clientRsaPublicKey, oaepSpec);
            byte[] encryptedAesKey = rsaCipher.doFinal(aesKey.getEncoded());

            String json = objectMapper.writeValueAsString(data);
            byte[] iv = new byte[GCM_IV_LEN];
            secureRandom.nextBytes(iv);

            Cipher aesCipher = Cipher.getInstance(AES_GCM_ALGORITHM);
            GCMParameterSpec gcmSpec = new GCMParameterSpec(GCM_TAG_BITS, iv);
            aesCipher.init(Cipher.ENCRYPT_MODE, aesKey, gcmSpec);

            byte[] encryptedCombined = aesCipher.doFinal(json.getBytes(StandardCharsets.UTF_8));

            Map<String, String> result = new HashMap<>(3);
            result.put("encryptedAesKey", Base64.getEncoder().encodeToString(encryptedAesKey));
            result.put("encryptedData", Base64.getEncoder().encodeToString(encryptedCombined));
            result.put("iv", Base64.getEncoder().encodeToString(iv));
            return result;
        } catch (GeneralSecurityException e) {
            log.error("加密过程发生安全异常", e);
            throw new RuntimeException("加密过程发生安全异常", e);
        } catch (Exception e) {
            log.error("响应数据加密失败", e);
            throw new RuntimeException("响应数据加密失败", e);
        }
    }
}
```

</TabItem>
<TabItem value="module" label="Module">

```java
package com.example.encryption;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

/**
 * Spring Boot 启动类
 */
@SpringBootApplication
public class EncryptionApplication {

    public static void main(String[] args) {
        SpringApplication.run(EncryptionApplication.class, args);
    }
}
```

</TabItem>
</Tabs>
</TabItem>

<TabItem value="fastapi" label="FastAPI">

:::info[依赖安装]
```bash
pip install cryptography
```
:::

<Tabs>
<TabItem value="router" label="Router">

```python
# encryption.py
import logging
from datetime import datetime, timezone
from typing import Annotated

from fastapi import APIRouter, Header
from fastapi.responses import JSONResponse
from pydantic import BaseModel, Field

from .services import EncryptionService

logger = logging.getLogger(__name__)
router = APIRouter(prefix='/api')

# 全局加密服务实例
encryption_service = EncryptionService()


class EncryptedPayload(BaseModel):
    encrypted_aes_key: str = Field(alias='encryptedAesKey')
    encrypted_data: str = Field(alias='encryptedData')
    iv: str


@router.get('/server-public-key')
def get_server_public_key():
    """获取服务端 RSA 公钥"""
    try:
        return {'publicKey': encryption_service.get_server_public_key()}
    except Exception as e:
        logger.error('获取服务器公钥失败: %s', e)
        return JSONResponse({'error': '获取公钥失败'}, status_code=500)


@router.post('/secure-data')
def receive_encrypted_data(payload: EncryptedPayload):
    """接收并解密前端数据"""
    try:
        business_data = encryption_service.decrypt_client_data(
            payload.encrypted_aes_key, payload.encrypted_data, payload.iv
        )

        return {
            'success': True,
            'message': '数据接收成功',
            'data': business_data,
        }
    except Exception as e:
        logger.error('解密前端数据失败: %s', e)
        return JSONResponse({'success': False, 'message': '数据解密失败'}, status_code=400)


@router.post('/encrypted-response')
def send_encrypted_data(
    client_public_key: Annotated[str | None, Header(alias='x-client-public-key')] = None,
):
    """发送加密数据给前端"""
    if not client_public_key:
        return JSONResponse({'error': '缺少客户端公钥'}, status_code=400)

    try:
        response_data = {
            'message': '这是来自服务器的敏感数据',
            'timestamp': datetime.now(timezone.utc).isoformat(),
            'userInfo': {'id': 123, 'role': 'admin'},
        }

        return encryption_service.encrypt_data_for_client(response_data, client_public_key)
    except Exception as e:
        logger.error('加密响应数据失败: %s', e)
        return JSONResponse({'error': '服务器加密失败'}, status_code=500)
```

</TabItem>
<TabItem value="service" label="Service">

```python
import json
import base64
import os
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

class EncryptionService:
    def __init__(self):
        # 生成服务端 RSA 密钥对
        self.server_private_key = rsa.generate_private_key(
            public_exponent=65537,
            key_size=2048,
        )
        self.server_public_key = self.server_private_key.public_key()

    def get_server_public_key(self):
        # 导出为 Base64 SPKI 格式
        public_bytes = self.server_public_key.public_bytes(
            encoding=serialization.Encoding.DER,
            format=serialization.PublicFormat.SubjectPublicKeyInfo
        )
        return base64.b64encode(public_bytes).decode('utf-8')

    # 1. 解密客户端加密上报的数据
    def decrypt_client_data(self, encrypted_aes_key, encrypted_data, iv):
        try:
            # a. 解密一次性对称密钥
            encrypted_key_bytes = base64.b64decode(encrypted_aes_key)
            aes_key_bytes = self.server_private_key.decrypt(
                encrypted_key_bytes,
                padding.OAEP(
                    mgf=padding.MGF1(algorithm=hashes.SHA256()),
                    algorithm=hashes.SHA256(),
                    label=None
                )
            )

            # b. 分离前端发送的混合密文，提取 16 字节验证标签
            combined_bytes = base64.b64decode(encrypted_data)
            if len(combined_bytes) < 16:
                raise ValueError("Ciphertext too short")
            ciphertext = combined_bytes[:-16]
            tag = combined_bytes[-16:]

            # c. 执行带完整性校验的 AES-GCM 解密（构造时显式传入 Tag）
            iv_bytes = base64.b64decode(iv)
            cipher = Cipher(algorithms.AES(aes_key_bytes), modes.GCM(iv_bytes, tag))
            decryptor = cipher.decryptor()
            decrypted = decryptor.update(ciphertext) + decryptor.finalize()

            return json.loads(decrypted.decode('utf-8'))
        except Exception as e:
            raise Exception(f"解密及完整性校验失败: {e}")

    # 2. 为客户端响应加密数据
    def encrypt_data_for_client(self, data, client_public_key_b64):
        try:
            # 导入客户端公钥
            client_pub_bytes = base64.b64decode(client_public_key_b64)
            client_public_key = serialization.load_der_public_key(client_pub_bytes)

            # a. 构造 256 位临时对称密钥
            aes_key = os.urandom(32)
            iv = os.urandom(12)

            # b. 用客户端 RSA 公钥加密 AES 密钥
            encrypted_aes_key = client_public_key.encrypt(
                aes_key,
                padding.OAEP(
                    mgf=padding.MGF1(algorithm=hashes.SHA256()),
                    algorithm=hashes.SHA256(),
                    label=None
                )
            )

            # c. AES-GCM 加密业务数据并拼接合包
            json_bytes = json.dumps(data).encode('utf-8')
            cipher = Cipher(algorithms.AES(aes_key), modes.GCM(iv))
            encryptor = cipher.encryptor()
            ciphertext = encryptor.update(json_bytes) + encryptor.finalize()
            tag = encryptor.tag

            # 拼接为 [密文 + Tag] 发送
            combined_data = ciphertext + tag

            return {
                'encryptedAesKey': base64.b64encode(encrypted_aes_key).decode('utf-8'),
                'encryptedData': base64.b64encode(combined_data).decode('utf-8'),
                'iv': base64.b64encode(iv).decode('utf-8')
            }
        except Exception as e:
            raise Exception(f"响应数据构建失败: {e}")
```

</TabItem>
</Tabs>
</TabItem>

<TabItem value="laravel" label="Laravel">

:::info[依赖安装]
Laravel 实现需要使用 `phpseclib` 库来支持 RSA-OAEP with SHA-256 加密：

```bash
composer require phpseclib/phpseclib:^3.0
```
:::

<Tabs>
<TabItem value="controller" label="Controller">

```php
<?php

namespace App\Http\Controllers;

use App\Services\EncryptionService;
use Exception;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;

class EncryptionController extends Controller
{
    private EncryptionService $encryptionService;

    public function __construct(EncryptionService $encryptionService)
    {
        $this->encryptionService = $encryptionService;
    }

    public function getServerPublicKey(): JsonResponse
    {
        try {
            $publicKey = $this->encryptionService->getServerPublicKey();
            return response()->json(['publicKey' => $publicKey]);
        } catch (Exception $e) {
            Log::error('获取服务器公钥失败: ' . $e->getMessage());
            return response()->json(['error' => '获取公钥失败'], 500);
        }
    }

    public function receiveEncryptedData(Request $request): JsonResponse
    {
        try {
            $encryptedAesKey = $request->input('encryptedAesKey');
            $encryptedData = $request->input('encryptedData');
            $iv = $request->input('iv');

            if (!$encryptedAesKey || !$encryptedData || !$iv) {
                return response()->json(['error' => '缺少必要参数'], 400);
            }

            $businessData = $this->encryptionService->decryptClientData(
                $encryptedAesKey,
                $encryptedData,
                $iv
            );

            return response()->json([
                'success' => true,
                'message' => '数据接收成功',
                'data'    => $businessData,
            ]);
        } catch (Exception $e) {
            Log::error('解密前端数据失败: ' . $e->getMessage());
            return response()->json([
                'success' => false,
                'message' => '数据解密失败',
            ], 400);
        }
    }

    public function sendEncryptedData(Request $request): JsonResponse
    {
        try {
            $clientPublicKey = $request->header('X-Client-Public-Key');
            if (!$clientPublicKey) {
                return response()->json(['error' => '缺少客户端公钥'], 400);
            }

            $responseData = [
                'message'   => '这是来自服务器的敏感数据',
                'timestamp' => now()->toISOString(),
                'userInfo'  => ['id' => 123, 'role' => 'admin'],
            ];

            $encryptedResponse = $this->encryptionService->encryptDataForClient(
                $responseData,
                $clientPublicKey
            );

            return response()->json($encryptedResponse);
        } catch (Exception $e) {
            Log::error('加密响应数据失败: ' . $e->getMessage());
            return response()->json(['error' => '服务器加密失败'], 500);
        }
    }
}
```

</TabItem>
<TabItem value="service" label="Service">

```php
<?php

namespace App\Services;

use Exception;
use phpseclib3\Crypt\RSA;

class EncryptionService
{
    private RSA\PrivateKey $serverPrivateKey;

    private string $serverPublicKey;

    public function __construct()
    {
        // 生成 2048 位 RSA 密钥对
        $this->serverPrivateKey = RSA::createKey(2048);
        $this->serverPublicKey = $this->serverPrivateKey->getPublicKey()->toString('PKCS8');
    }

    public function getServerPublicKey(): string
    {
        // 移除 PEM 头尾和换行符，只返回 Base64 编码的公钥
        return str_replace(
            ['-----BEGIN PUBLIC KEY-----', '-----END PUBLIC KEY-----', "\n", "\r"],
            '',
            $this->serverPublicKey
        );
    }

    public function decryptClientData(
        string $encryptedAesKey,
        string $encryptedData,
        string $iv
    ): array {
        try {
            // a. 使用 RSA-OAEP/SHA-256 解密 AES 密钥
            $encryptedKeyBinary = base64_decode($encryptedAesKey);

            $privateKey = $this->serverPrivateKey
                ->withPadding(RSA::ENCRYPTION_OAEP)
                ->withHash('sha256')
                ->withMGFHash('sha256');

            $aesKey = $privateKey->decrypt($encryptedKeyBinary);

            // b. 分离混合密文 [密文 + 16 字节 Tag]
            $combinedBinary = base64_decode($encryptedData);
            if (strlen($combinedBinary) < 16) {
                throw new Exception('密文包长度异常');
            }
            $ciphertext = substr($combinedBinary, 0, -16);
            $tag = substr($combinedBinary, -16);

            // c. AES-GCM 解密并验证完整性
            $decrypted = openssl_decrypt(
                $ciphertext,
                'aes-256-gcm',
                $aesKey,
                OPENSSL_RAW_DATA,
                base64_decode($iv),
                $tag
            );

            if ($decrypted === false) {
                throw new Exception('数据完整性校验失败，密文或已被篡改');
            }

            return json_decode($decrypted, true);
        } catch (Exception $e) {
            throw new Exception('数据解密异常: ' . $e->getMessage());
        }
    }

    public function encryptDataForClient(array $data, string $clientPublicKeyB64): array
    {
        try {
            // a. 重新组装 PEM 格式的客户端公钥
            $clientPublicKeyPem = "-----BEGIN PUBLIC KEY-----\n" .
                chunk_split($clientPublicKeyB64, 64, "\n") .
                "-----END PUBLIC KEY-----\n";

            // b. 加载客户端公钥并设置 RSA-OAEP SHA-256
            $clientPublicKey = RSA::loadPublicKey($clientPublicKeyPem)
                ->withPadding(RSA::ENCRYPTION_OAEP)
                ->withHash('sha256')
                ->withMGFHash('sha256');

            // c. 生成对称 AES 密钥和 IV
            $aesKey = random_bytes(32);
            $iv = random_bytes(12);

            // d. 使用客户端公钥加密 AES 密钥
            $encryptedAesKey = $clientPublicKey->encrypt($aesKey);

            // e. AES-GCM 加密业务数据
            $jsonData = json_encode($data);
            $tag = '';
            $ciphertext = openssl_encrypt(
                $jsonData,
                'aes-256-gcm',
                $aesKey,
                OPENSSL_RAW_DATA,
                $iv,
                $tag,
                '',
                16
            );

            // f. 拼接 [密文 + Tag]
            $combined = $ciphertext . $tag;

            return [
                'encryptedAesKey' => base64_encode($encryptedAesKey),
                'encryptedData'   => base64_encode($combined),
                'iv'              => base64_encode($iv),
            ];
        } catch (Exception $e) {
            throw new Exception('构建响应密文失败: ' . $e->getMessage());
        }
    }
}
```

</TabItem>
<TabItem value="routes" label="Routes">

```php
<?php

use App\Http\Controllers\EncryptionController;
use Illuminate\Support\Facades\Route;

Route::get('/server-public-key', [EncryptionController::class, 'getServerPublicKey']);
Route::post('/secure-data', [EncryptionController::class, 'receiveEncryptedData']);
Route::post('/encrypted-response', [EncryptionController::class, 'sendEncryptedData']);
```

</TabItem>
</Tabs>
</TabItem>

<TabItem value="aspnet" label="ASP.NET Core">
<Tabs>
<TabItem value="service" label="Service">

```csharp
using System;
using System.Security.Cryptography;
using System.Text;
using System.Text.Json;

namespace EncryptionApi.Services
{
    public class EncryptionService : IDisposable
    {
        private readonly RSA _serverRsa;

        public EncryptionService()
        {
            // 初始化非对称 RSA 容器
            _serverRsa = RSA.Create(2048);
        }

        public void Dispose()
        {
            _serverRsa.Dispose();
        }

        public string GetServerPublicKey()
        {
            var publicKeyBytes = _serverRsa.ExportSubjectPublicKeyInfo();
            return Convert.ToBase64String(publicKeyBytes);
        }

        // 1. 解密前端发送的合包数据
        public T DecryptClientData<T>(string encryptedAesKey, string encryptedData, string iv)
        {
            try
            {
                // a. 使用 RSA-OAEP / SHA-256 解密一次性 AES 密钥
                var encryptedAesKeyBytes = Convert.FromBase64String(encryptedAesKey);
                var aesKeyBytes = _serverRsa.Decrypt(encryptedAesKeyBytes, RSAEncryptionPadding.OaepSha256);

                // b. 拆解混合密文流，截取出尾部的 16 字节校验标签
                var combined = Convert.FromBase64String(encryptedData);
                if (combined.Length < 16) throw new InvalidOperationException("密文太短");
                
                var ciphertext = combined[..^16];
                var tag = combined[^16..];

                var ivBytes = Convert.FromBase64String(iv);
                byte[] decryptedBytes = new byte[ciphertext.Length];

                // c. AesGcm 构造时声明 Tag 长度（.NET 8 起要求显式指定）
                using (var aesGcm = new AesGcm(aesKeyBytes, 16))
                {
                    aesGcm.Decrypt(ivBytes, ciphertext, tag, decryptedBytes);
                }

                var json = Encoding.UTF8.GetString(decryptedBytes);
                return JsonSerializer.Deserialize<T>(json) ?? throw new InvalidOperationException("反序列化失败");
            }
            catch (Exception ex)
            {
                throw new InvalidOperationException("解密失败，密文已被损坏或签名无效", ex);
            }
        }

        // 2. 为前端构建安全响应
        public EncryptedResponse EncryptDataForClient<T>(T data, string clientPublicKeyB64)
        {
            try
            {
                // 导入前端 RSA 公钥
                var clientPublicKeyBytes = Convert.FromBase64String(clientPublicKeyB64);
                using var clientRsa = RSA.Create();
                clientRsa.ImportSubjectPublicKeyInfo(clientPublicKeyBytes, out _);

                // a. 产生安全的密钥及随机 IV
                byte[] aesKey = new byte[32];
                byte[] iv = new byte[12];
                RandomNumberGenerator.Fill(aesKey);
                RandomNumberGenerator.Fill(iv);

                // b. 加密对称密钥
                var encryptedAesKey = clientRsa.Encrypt(aesKey, RSAEncryptionPadding.OaepSha256);

                // c. 对业务数据执行 AES-GCM 格式加密
                var json = JsonSerializer.Serialize(data);
                var jsonBytes = Encoding.UTF8.GetBytes(json);

                byte[] ciphertext = new byte[jsonBytes.Length];
                byte[] tag = new byte[16];

                using (var aesGcm = new AesGcm(aesKey, 16))
                {
                    aesGcm.Encrypt(iv, jsonBytes, ciphertext, tag);
                }

                // d. 组装合包，使后端的 C# 加密输出结构与前端 Web Crypto 的输入契合
                byte[] combined = new byte[ciphertext.Length + tag.Length];
                Buffer.BlockCopy(ciphertext, 0, combined, 0, ciphertext.Length);
                Buffer.BlockCopy(tag, 0, combined, ciphertext.Length, tag.Length);

                return new EncryptedResponse
                {
                    EncryptedAesKey = Convert.ToBase64String(encryptedAesKey),
                    EncryptedData = Convert.ToBase64String(combined),
                    Iv = Convert.ToBase64String(iv)
                };
            }
            catch (Exception ex)
            {
                throw new InvalidOperationException("响应加密构建失败", ex);
            }
        }
    }

    public class EncryptedResponse
    {
        public string EncryptedAesKey { get; set; } = string.Empty;
        public string EncryptedData { get; set; } = string.Empty;
        public string Iv { get; set; } = string.Empty;
    }
}
```

</TabItem>
<TabItem value="controller" label="Controller">

```csharp
using EncryptionApi.Services;
using Microsoft.AspNetCore.Mvc;

namespace EncryptionApi.Controllers
{
    [ApiController]
    [Route("api")]
    public class EncryptionController : ControllerBase
    {
        private readonly EncryptionService _encryptionService;
        private readonly ILogger<EncryptionController> _logger;

        public EncryptionController(EncryptionService encryptionService, ILogger<EncryptionController> logger)
        {
            _encryptionService = encryptionService;
            _logger = logger;
        }

        [HttpGet("server-public-key")]
        public IActionResult GetServerPublicKey()
        {
            try
            {
                var publicKey = _encryptionService.GetServerPublicKey();
                return Ok(new { publicKey });
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "获取服务器公钥失败");
                return StatusCode(500, new { error = "获取公钥失败" });
            }
        }

        [HttpPost("secure-data")]
        public IActionResult ReceiveEncryptedData([FromBody] EncryptedRequest? request)
        {
            try
            {
                if (request == null ||
                    string.IsNullOrEmpty(request.EncryptedAesKey) || 
                    string.IsNullOrEmpty(request.EncryptedData) || 
                    string.IsNullOrEmpty(request.Iv))
                {
                    return BadRequest(new { error = "缺少必要参数" });
                }

                var businessData = _encryptionService.DecryptClientData<object>(
                    request.EncryptedAesKey, 
                    request.EncryptedData, 
                    request.Iv
                );

                return Ok(new 
                { 
                    success = true, 
                    message = "数据接收成功", 
                    data = businessData 
                });
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "解密前端数据失败");
                return BadRequest(new { success = false, message = "数据解密失败" });
            }
        }

        [HttpPost("encrypted-response")]
        public IActionResult SendEncryptedData()
        {
            try
            {
                var clientPublicKey = Request.Headers["X-Client-Public-Key"].FirstOrDefault();
                if (string.IsNullOrEmpty(clientPublicKey))
                {
                    return BadRequest(new { error = "缺少客户端公钥" });
                }

                var responseData = new
                {
                    message = "这是来自服务器的敏感数据",
                    timestamp = DateTime.UtcNow.ToString("O"),
                    userInfo = new { id = 123, role = "admin" }
                };

                var encryptedResponse = _encryptionService.EncryptDataForClient(responseData, clientPublicKey);

                return Ok(encryptedResponse);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "加密响应数据失败");
                return StatusCode(500, new { error = "服务器加密失败" });
            }
        }
    }

    public class EncryptedRequest
    {
        public string EncryptedAesKey { get; set; } = string.Empty;
        public string EncryptedData { get; set; } = string.Empty;
        public string Iv { get; set; } = string.Empty;
    }
}
```

</TabItem>
<TabItem value="program" label="Program">

```csharp
using EncryptionApi.Services;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddSingleton<EncryptionService>();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

</TabItem>
</Tabs>
</TabItem>
</Tabs>

### 后端到前端加密

后端生成随机 AES 密钥加密响应数据，然后使用前端公钥加密 AES 密钥，前端接收后用私钥解密得到 AES 密钥，再用此密钥解密业务数据。

```mermaid
sequenceDiagram
    participant 前端
    participant 后端

    前端->>前端: 1. 动态生成客户端 RSA 密钥对
    前端->>后端: 2. 发起业务请求，并在 Header 携带前端公钥 (X-Client-Public-Key)
    后端->>后端: 3. 随机生成 32 字节 AES 密钥 (SERVER_AES_KEY)
    后端->>后端: 4. 使用 SERVER_AES_KEY + IV 对响应数据进行 AES-GCM 加密，产生 [密文 + Tag]
    后端->>后端: 5. 使用前端 RSA 公钥加密 SERVER_AES_KEY
    后端-->>前端: 6. 返回 Payload (加密后的 AES 密钥 + 混合密文 + IV)
    前端->>前端: 7. 用前端 RSA 私钥解密获取 SERVER_AES_KEY
    前端->>前端: 8. 传入 Tag、IV，使用 SERVER_AES_KEY 完成 GCM 解密及校验
```

#### 前端实现

```ts
import {
  generateClientKeyPair,
  exportClientPublicKey,
  decryptFromServer,
} from '@/utils/crypto';

export const fetchSensitiveData = async () => {
  try {
    // 1. 动态生成客户端临时的 RSA 密钥对
    const { publicKey, privateKey } = await generateClientKeyPair();
    const clientPublicKeyBase64 = await exportClientPublicKey(publicKey);

    // 2. 发起请求，携带前端公钥供后端加密使用
    const response = await fetch('/api/finance/statements', {
      method: 'GET',
      headers: {
        'X-Client-Public-Key': clientPublicKeyBase64,
      },
    });

    const encryptedResponsePayload = await response.json();

    // 3. 使用前端私钥解密后端返回的 Payload
    const decryptedData = await decryptFromServer(encryptedResponsePayload, privateKey);
    return decryptedData;
  } catch (error) {
    console.error('获取或解密数据失败:', error);
    throw error;
  }
};
```

### 密码字段的传输

密码字段在混合加密的基础上增加一层处理：浏览器端先对密码做一次带固定盐的 PBKDF2 哈希，再将哈希值与时间戳、随机数一起加密后传输，服务端解密后得到的是哈希值而不是密码明文。该做法参照微信小程序安全键盘的接口传输方式，区别在于微信将哈希值直接保存并用于比对，本方案要求服务端对收到的哈希值再做一次 Argon2id 后入库。

职责划分如下：

- **浏览器端**：计算 `hex(PBKDF2-SHA256(密码, 应用级固定盐, 600000 次迭代, 256 位))`，使用 Web Crypto API 的 `crypto.subtle.deriveBits` 实现，不引入第三方哈希库。固定盐为应用级常量，不同应用使用不同的值。
- **服务端**：解密后依次校验时间戳与随机数，再对收到的 `password` 做 Argon2id（每用户随机盐，OWASP 最低参数 m=19456、t=2、p=1）后入库，登录时以 Argon2id 比对。

浏览器端的哈希只用于避免密码明文出现在传输链路中，不属于密码存储，入库前必须由服务端完成 Argon2id 计算。哈希值与随机数采用十六进制编码，与微信安全键盘 `pbkdf_hmac_hex` 的输出形式一致。哈希值的编码方式在上线后不可更改：Argon2id 的输入是编码后的文本，编码改变后同一密码得到的字符串随之改变，已入库的记录将无法通过比对。

加密前的明文包示例如下，`password` 为浏览器端哈希值：

```json
{
  "password": "66227788e7c408db4e70db212e3eb8f792a229108b23d3e49604f6c46f2386b2",
  "timestamp": 1763126400,
  "nonce": "69c68d92dd7353223bb1f9c44bc84c4f"
}
```

| 字段 | 说明 |
|---|---|
| `password` | 密码经 PBKDF2-SHA256 计算得到的结果，256 位，以 64 个十六进制字符表示 |
| `timestamp` | 浏览器端发出请求时的时间，单位为秒 |
| `nonce` | 每次请求随机生成的 16 字节随机数，以 32 个十六进制字符表示 |

```mermaid
sequenceDiagram
    participant 前端
    participant 后端

    前端->>前端: 1. 使用应用级固定盐对密码做 PBKDF2-SHA256 哈希
    前端->>前端: 2. 组装明文包（password、timestamp、nonce）
    前端->>后端: 3. 请求服务端 RSA 公钥
    后端-->>前端: 4. 返回 RSA 公钥 (SERVER_PUBLIC_KEY)
    前端->>前端: 5. 使用 encryptForServer 加密明文包，得到 EncryptedPayload
    前端->>后端: 6. 发送登录或注册请求，password 字段为 EncryptedPayload
    后端->>后端: 7. 解密得到明文包
    后端->>后端: 8. 校验 timestamp 与服务器时间的差值是否在 60 秒内
    后端->>后端: 9. 校验 nonce 是否首次出现
    后端->>后端: 10. 对 password 做 Argon2id 后入库或比对
```

#### 前端实现

```ts
import {
  importServerPublicKey,
  encryptForServer,
  type EncryptedPayload,
} from '@/utils/crypto';

// 应用级固定盐，不同应用应使用不同的值
const PASSWORD_SALT = new TextEncoder().encode('example-app-password-salt');
const PBKDF2_ITERATIONS = 600_000;

const toHex = (bytes: Uint8Array): string =>
  Array.from(bytes, (byte) => byte.toString(16).padStart(2, '0')).join('');

type PasswordPayload = {
  password: string; // 密码经 PBKDF2-SHA256 后的十六进制字符串
  timestamp: number; // 当前时间，单位为秒
  nonce: string; // 16 字节随机数的十六进制字符串
};

export const hashPassword = async (password: string): Promise<string> => {
  const keyMaterial = await crypto.subtle.importKey(
    'raw',
    new TextEncoder().encode(password),
    'PBKDF2',
    false,
    ['deriveBits'],
  );
  const bits = await crypto.subtle.deriveBits(
    { name: 'PBKDF2', salt: PASSWORD_SALT, iterations: PBKDF2_ITERATIONS, hash: 'SHA-256' },
    keyMaterial,
    256,
  );
  return toHex(new Uint8Array(bits));
};

export const buildPasswordPayload = async (password: string): Promise<PasswordPayload> => ({
  password: await hashPassword(password),
  timestamp: Math.floor(Date.now() / 1000),
  nonce: toHex(crypto.getRandomValues(new Uint8Array(16))),
});

export const encryptPasswordForServer = async (password: string): Promise<EncryptedPayload> => {
  const response = await fetch('/api/server-public-key');
  const { publicKey } = await response.json();
  const serverPublicKey = await importServerPublicKey(publicKey);
  return encryptForServer(await buildPasswordPayload(password), serverPublicKey);
};
```

#### 后端实现

各框架示例接收请求体中的 `password`（`EncryptedPayload` 对象），经上文的 `decryptClientData` 解密得到明文包，随后依次完成时间戳校验、随机数去重与 Argon2id 计算。随机数去重依赖缓存，多实例部署时缓存需在所有实例间共享（如 Redis），缓存 TTL 与时间窗口保持一致。示例中的用户表读写（`UserRepository`，或含 `username`、`email`、`password_hash` 字段的 `User` 模型）需按实际项目实现。

<Tabs>
<TabItem value="password-nestjs" label="NestJS" default>

:::info[依赖安装]
```bash
npm install ioredis
```

随机数去重使用 `ioredis`，NestJS 官方文档的 Redis 传输器同样基于该客户端。Argon2id 使用 Node.js 内置的 `node:crypto`（`argon2` 与 `argon2Sync` 自 Node.js v24.7.0 起提供），无需引入第三方包。该接口只返回派生密钥，既不生成 PHC 格式字符串，也没有提供校验函数，示例按 `$argon2id$v=19$m=19456,t=2,p=1$盐$哈希` 的结构自行拼接，校验时按入库串中记录的参数与盐重新计算并比对。
:::

<Tabs>
<TabItem value="password-nestjs-service" label="Service">

```typescript
import { Inject, Injectable } from '@nestjs/common';
import { Redis } from 'ioredis';
import { argon2, randomBytes, timingSafeEqual } from 'node:crypto';
import { EncryptionService } from '../encryption/encryption.service';
import { REDIS_CLIENT } from '../redis/redis.module';

export interface EncryptedPayload {
  encryptedAesKey: string;
  encryptedData: string;
  iv: string;
}

interface PasswordPayload {
  password: string;
  timestamp: number;
  nonce: string;
}

export interface UserRepository {
  create(email: string, passwordHash: string): Promise<void>;
  findPasswordHashByUsername(username: string): Promise<string | null>;
}

interface Argon2Parameters {
  memory: number;
  passes: number;
  parallelism: number;
  tagLength: number;
}

// 参数取 OWASP 建议的最低配置：内存 19456 KiB、2 次迭代、并行度 1
const ARGON2_PARAMETERS: Argon2Parameters = {
  memory: 19456,
  passes: 2,
  parallelism: 1,
  tagLength: 32,
};
const PHC_PREFIX = `$argon2id$v=19$m=${ARGON2_PARAMETERS.memory},t=${ARGON2_PARAMETERS.passes},p=${ARGON2_PARAMETERS.parallelism}$`;

// PHC 格式使用不带填充的 Base64
const toPhcBase64 = (bytes: Buffer): string => bytes.toString('base64').replace(/=+$/, '');

// 采用异步版本，避免 Argon2id 的计算阻塞事件循环
const deriveArgon2id = (
  message: string,
  nonce: Buffer,
  { memory, passes, parallelism, tagLength }: Argon2Parameters,
): Promise<Buffer> =>
  new Promise((resolve, reject) => {
    argon2(
      'argon2id',
      { message, nonce, memory, passes, parallelism, tagLength },
      (err, derivedKey) => (err ? reject(err) : resolve(derivedKey)),
    );
  });

@Injectable()
export class PasswordService {
  private static readonly MAX_CLOCK_SKEW_SECONDS = 60;

  constructor(
    @Inject(REDIS_CLIENT) private readonly redis: Redis,
    private readonly encryptionService: EncryptionService,
  ) {}

  // 解密并校验密码字段，返回可用于 Argon2id 计算的哈希值
  async resolvePassword(payload: EncryptedPayload): Promise<string> {
    const data = this.encryptionService.decryptClientData(
      payload.encryptedAesKey,
      payload.encryptedData,
      payload.iv,
    ) as PasswordPayload;

    if (Math.abs(Math.floor(Date.now() / 1000) - data.timestamp) > PasswordService.MAX_CLOCK_SKEW_SECONDS) {
      throw new Error('请求已过期');
    }

    // NX 保证并发下只有一个请求写入成功，返回 null 说明 nonce 已被使用
    const isFirstUse = await this.redis.set(
      `password:nonce:${data.nonce}`,
      '1',
      'EX',
      PasswordService.MAX_CLOCK_SKEW_SECONDS,
      'NX',
    );
    if (isFirstUse === null) {
      throw new Error('请求重复提交');
    }

    return data.password;
  }

  // 盐随机生成，与计算结果一起按 PHC 格式拼接入库
  async hashPassword(hashedPassword: string): Promise<string> {
    const salt = randomBytes(16);
    const derivedKey = await deriveArgon2id(hashedPassword, salt, ARGON2_PARAMETERS);
    return `${PHC_PREFIX}${toPhcBase64(salt)}$${toPhcBase64(derivedKey)}`;
  }

  // 按入库串中记录的参数与盐重新计算，再做常量时间比对
  async verifyPassword(storedHash: string, hashedPassword: string): Promise<boolean> {
    const [, algorithm, , parameterText, salt, expectedKey] = storedHash.split('$');
    const parameters: Record<string, string> = Object.fromEntries(
      parameterText.split(',').map((item) => item.split('=')),
    );
    const expected = Buffer.from(expectedKey, 'base64');
    const derivedKey = await deriveArgon2id(hashedPassword, Buffer.from(salt, 'base64'), {
      memory: Number(parameters.m),
      passes: Number(parameters.t),
      parallelism: Number(parameters.p),
      tagLength: expected.length,
    });
    return timingSafeEqual(derivedKey, expected);
  }
}
```

</TabItem>
<TabItem value="password-nestjs-controller" label="Controller">

```typescript
import {
  Body,
  Controller,
  HttpException,
  HttpStatus,
  Post,
} from '@nestjs/common';
import { EncryptedPayload, PasswordService, UserRepository } from './password.service';

@Controller('api/auth')
export class AuthController {
  constructor(
    private readonly passwordService: PasswordService,
    private readonly userRepository: UserRepository,
  ) {}

  @Post('register')
  async register(
    @Body() body: { email: string; agreeTerms: boolean; password: EncryptedPayload },
  ) {
    let passwordHash: string;
    try {
      const hashedPassword = await this.passwordService.resolvePassword(body.password);
      passwordHash = await this.passwordService.hashPassword(hashedPassword);
    } catch {
      throw new HttpException('注册请求无效', HttpStatus.BAD_REQUEST);
    }

    await this.userRepository.create(body.email, passwordHash);
    return { success: true };
  }

  @Post('login')
  async login(
    @Body() body: { username: string; password: EncryptedPayload; remember: boolean },
  ) {
    let hashedPassword: string;
    try {
      hashedPassword = await this.passwordService.resolvePassword(body.password);
    } catch {
      throw new HttpException('登录请求无效', HttpStatus.BAD_REQUEST);
    }

    const storedHash = await this.userRepository.findPasswordHashByUsername(body.username);
    const verified =
      storedHash !== null &&
      (await this.passwordService.verifyPassword(storedHash, hashedPassword));
    if (!verified) {
      throw new HttpException('账号或密码错误', HttpStatus.UNAUTHORIZED);
    }

    // 此处生成认证 token 并返回
    return { success: true };
  }
}
```

</TabItem>
<TabItem value="password-nestjs-module" label="Module">

```typescript
import { Global, Module } from '@nestjs/common';
import { Redis } from 'ioredis';

export const REDIS_CLIENT = Symbol('REDIS_CLIENT');

@Global()
@Module({
  providers: [
    {
      provide: REDIS_CLIENT,
      // ioredis 在实例化后自动连接
      useFactory: () => new Redis(process.env.REDIS_URL ?? 'redis://localhost:6379'),
    },
  ],
  exports: [REDIS_CLIENT],
})
export class RedisModule {}
```

</TabItem>
</Tabs>

</TabItem>
<TabItem value="password-springboot" label="Spring Boot">

:::info[依赖安装]
`Argon2PasswordEncoder` 位于 `spring-security-crypto`，依赖 Bouncy Castle（`bcprov-jdk18on`）提供的 Argon2 实现；随机数去重使用 `spring-boot-starter-data-redis`。
:::

<Tabs>
<TabItem value="password-springboot-service" label="Service">

```java
// model/EncryptedPayload.java
package com.example.auth.model;

public record EncryptedPayload(String encryptedAesKey, String encryptedData, String iv) {}

// repository/UserRepository.java
package com.example.auth.repository;

public interface UserRepository {
    void create(String email, String passwordHash);

    String findPasswordHashByUsername(String username);
}
```

```java
// service/PasswordService.java
package com.example.auth.service;

import com.example.auth.model.EncryptedPayload;
import com.example.encryption.service.EncryptionService;
import lombok.RequiredArgsConstructor;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.security.crypto.argon2.Argon2PasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

import java.time.Duration;
import java.time.Instant;
import java.util.Map;

@Service
@RequiredArgsConstructor
public class PasswordService {

    private static final long MAX_CLOCK_SKEW_SECONDS = 60;

    private final EncryptionService encryptionService;
    private final StringRedisTemplate redisTemplate;

    // 构造参数依次为盐长度、哈希长度、并行度、内存（KiB）、迭代次数
    private final PasswordEncoder passwordEncoder = new Argon2PasswordEncoder(16, 32, 1, 19456, 2);

    @SuppressWarnings("unchecked")
    public String resolvePassword(EncryptedPayload payload) {
        Map<String, Object> data = (Map<String, Object>) encryptionService.decryptClientData(
                payload.encryptedAesKey(), payload.encryptedData(), payload.iv());

        long timestamp = ((Number) data.get("timestamp")).longValue();
        if (Math.abs(Instant.now().getEpochSecond() - timestamp) > MAX_CLOCK_SKEW_SECONDS) {
            throw new IllegalArgumentException("请求已过期");
        }

        // setIfAbsent 仅在键不存在时写入，返回 false 说明 nonce 已被使用
        Boolean isFirstUse = redisTemplate.opsForValue().setIfAbsent(
                "password:nonce:" + data.get("nonce"), "1", Duration.ofSeconds(MAX_CLOCK_SKEW_SECONDS));
        if (!Boolean.TRUE.equals(isFirstUse)) {
            throw new IllegalArgumentException("请求重复提交");
        }

        return (String) data.get("password");
    }

    public String hashPassword(String hashedPassword) {
        return passwordEncoder.encode(hashedPassword);
    }

    public boolean verifyPassword(String storedHash, String hashedPassword) {
        return passwordEncoder.matches(hashedPassword, storedHash);
    }
}
```

</TabItem>
<TabItem value="password-springboot-controller" label="Controller">

```java
package com.example.auth.controller;

import com.example.auth.model.EncryptedPayload;
import com.example.auth.repository.UserRepository;
import com.example.auth.service.PasswordService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.Map;

@RestController
@RequiredArgsConstructor
@RequestMapping("/api/auth")
public class AuthController {

    public record RegisterRequest(String email, boolean agreeTerms, EncryptedPayload password) {}

    public record LoginRequest(String username, EncryptedPayload password, boolean remember) {}

    private final PasswordService passwordService;
    private final UserRepository userRepository;

    @PostMapping("/register")
    public ResponseEntity<Map<String, Object>> register(@RequestBody RegisterRequest request) {
        String passwordHash;
        try {
            passwordHash = passwordService.hashPassword(passwordService.resolvePassword(request.password()));
        } catch (IllegalArgumentException e) {
            return ResponseEntity.badRequest().body(Map.of("success", false, "message", e.getMessage()));
        }

        userRepository.create(request.email(), passwordHash);
        return ResponseEntity.ok(Map.of("success", true));
    }

    @PostMapping("/login")
    public ResponseEntity<Map<String, Object>> login(@RequestBody LoginRequest request) {
        String hashedPassword;
        try {
            hashedPassword = passwordService.resolvePassword(request.password());
        } catch (IllegalArgumentException e) {
            return ResponseEntity.badRequest().body(Map.of("success", false, "message", e.getMessage()));
        }

        String storedHash = userRepository.findPasswordHashByUsername(request.username());
        if (storedHash == null || !passwordService.verifyPassword(storedHash, hashedPassword)) {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED)
                    .body(Map.of("success", false, "message", "账号或密码错误"));
        }

        // 此处生成认证 token 并返回
        return ResponseEntity.ok(Map.of("success", true));
    }
}
```

</TabItem>
</Tabs>

</TabItem>
<TabItem value="password-fastapi" label="FastAPI">

:::info[依赖安装]
```bash
pip install argon2-cffi redis
```

Argon2id 使用 `argon2-cffi` 的 `PasswordHasher`，`hash` 输出 PHC 格式字符串，`verify` 在密码不匹配时抛出 `VerifyMismatchError`；随机数去重使用 `redis-py` 的异步客户端 `redis.asyncio`，`set` 配合 `nx=True` 保证并发下只有一个请求写入成功。Argon2id 属于 CPU 密集计算，示例通过 `run_in_threadpool` 交给线程池执行，避免阻塞事件循环。使用前需在 `get_user_repository` 中返回项目实际的用户表访问实现。
:::

<Tabs>
<TabItem value="password-fastapi-service" label="Service">

```python
# schemas.py
from pydantic import BaseModel, Field


class EncryptedPayload(BaseModel):
    encrypted_aes_key: str = Field(alias='encryptedAesKey')
    encrypted_data: str = Field(alias='encryptedData')
    iv: str


class RegisterRequest(BaseModel):
    email: str
    agree_terms: bool = Field(alias='agreeTerms')
    password: EncryptedPayload


class LoginRequest(BaseModel):
    username: str
    password: EncryptedPayload
    remember: bool


# repository.py
from typing import Protocol


class UserRepository(Protocol):
    async def create(self, email: str, password_hash: str) -> None: ...

    async def find_password_hash_by_username(self, username: str) -> str | None: ...
```

```python
# services.py，与 EncryptionService 位于同一文件
import time

from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError
from fastapi.concurrency import run_in_threadpool
from redis.asyncio import Redis

from .schemas import EncryptedPayload

MAX_CLOCK_SKEW_SECONDS = 60

# 参数取 OWASP 建议的最低配置：内存 19456 KiB、2 次迭代、并行度 1
password_hasher = PasswordHasher(time_cost=2, memory_cost=19456, parallelism=1)


class PasswordService:
    def __init__(self, encryption_service: EncryptionService, redis: Redis):
        self.encryption_service = encryption_service
        self.redis = redis

    # 解密并校验密码字段，返回可用于 Argon2id 计算的哈希值
    async def resolve_password(self, payload: EncryptedPayload) -> str:
        data = self.encryption_service.decrypt_client_data(
            payload.encrypted_aes_key, payload.encrypted_data, payload.iv
        )

        if abs(int(time.time()) - data['timestamp']) > MAX_CLOCK_SKEW_SECONDS:
            raise ValueError('请求已过期')

        # NX 保证并发下只有一个请求写入成功，返回 None 说明 nonce 已被使用
        if not await self.redis.set(
            f"password:nonce:{data['nonce']}", '1', ex=MAX_CLOCK_SKEW_SECONDS, nx=True
        ):
            raise ValueError('请求重复提交')

        return data['password']

    # Argon2id 为 CPU 密集计算，放入线程池执行，避免阻塞事件循环
    @staticmethod
    async def hash_password(hashed_password: str) -> str:
        return await run_in_threadpool(password_hasher.hash, hashed_password)

    @staticmethod
    async def verify_password(stored_hash: str, hashed_password: str) -> bool:
        try:
            return await run_in_threadpool(password_hasher.verify, stored_hash, hashed_password)
        except VerifyMismatchError:
            return False
```

</TabItem>
<TabItem value="password-fastapi-router" label="Router">

```python
# dependencies.py
from redis.asyncio import Redis

from .encryption import encryption_service
from .repository import UserRepository
from .services import PasswordService

# 复用提供公钥接口的 EncryptionService 实例，保证解密使用同一密钥对
password_service = PasswordService(encryption_service, Redis.from_url('redis://localhost:6379'))


def get_password_service() -> PasswordService:
    return password_service


def get_user_repository() -> UserRepository:
    raise NotImplementedError
```

```python
# auth.py
from typing import Annotated

from fastapi import APIRouter, Depends
from fastapi.responses import JSONResponse

from .dependencies import get_password_service, get_user_repository
from .repository import UserRepository
from .schemas import LoginRequest, RegisterRequest
from .services import PasswordService

router = APIRouter(prefix='/api/auth')


@router.post('/register')
async def register(
    request: RegisterRequest,
    password_service: Annotated[PasswordService, Depends(get_password_service)],
    user_repository: Annotated[UserRepository, Depends(get_user_repository)],
):
    """邮箱注册"""
    try:
        hashed_password = await password_service.resolve_password(request.password)
        password_hash = await password_service.hash_password(hashed_password)
    except Exception:
        return JSONResponse({'success': False, 'message': '注册请求无效'}, status_code=400)

    await user_repository.create(request.email, password_hash)
    return {'success': True}


@router.post('/login')
async def login(
    request: LoginRequest,
    password_service: Annotated[PasswordService, Depends(get_password_service)],
    user_repository: Annotated[UserRepository, Depends(get_user_repository)],
):
    """用户名密码登录"""
    try:
        hashed_password = await password_service.resolve_password(request.password)
    except Exception:
        return JSONResponse({'success': False, 'message': '登录请求无效'}, status_code=400)

    stored_hash = await user_repository.find_password_hash_by_username(request.username)
    verified = stored_hash is not None and await password_service.verify_password(
        stored_hash, hashed_password
    )
    if not verified:
        return JSONResponse({'success': False, 'message': '账号或密码错误'}, status_code=401)

    # 此处生成认证 token 并返回
    return {'success': True}
```

</TabItem>
</Tabs>

</TabItem>
<TabItem value="password-laravel" label="Laravel">

:::info[依赖安装]
在 `.env` 中设置 `HASH_DRIVER=argon2id`，`Hash::make` 与 `Hash::check` 即使用 Argon2id。
:::

<Tabs>
<TabItem value="password-laravel-service" label="Service">

```php
<?php

namespace App\Services;

use Exception;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Hash;

class PasswordService
{
    private const MAX_CLOCK_SKEW_SECONDS = 60;

    public function __construct(private readonly EncryptionService $encryptionService)
    {
    }

    // 解密并校验密码字段，返回可用于 Argon2id 计算的哈希值
    public function resolvePassword(array $payload): string
    {
        $data = $this->encryptionService->decryptClientData(
            $payload['encryptedAesKey'],
            $payload['encryptedData'],
            $payload['iv'],
        );

        if (abs(time() - $data['timestamp']) > self::MAX_CLOCK_SKEW_SECONDS) {
            throw new Exception('请求已过期');
        }

        // add 仅在键不存在时写入，返回 false 说明 nonce 已被使用
        if (!Cache::add('password:nonce:' . $data['nonce'], 1, self::MAX_CLOCK_SKEW_SECONDS)) {
            throw new Exception('请求重复提交');
        }

        return $data['password'];
    }

    public function hashPassword(string $hashedPassword): string
    {
        return Hash::make($hashedPassword);
    }

    public function verifyPassword(string $storedHash, string $hashedPassword): bool
    {
        return Hash::check($hashedPassword, $storedHash);
    }
}
```

</TabItem>
<TabItem value="password-laravel-controller" label="Controller">

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use App\Services\PasswordService;
use Exception;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;

class AuthController extends Controller
{
    public function __construct(private readonly PasswordService $passwordService)
    {
    }

    public function register(Request $request): JsonResponse
    {
        try {
            $hashedPassword = $this->resolvePassword($request);
            $passwordHash = $this->passwordService->hashPassword($hashedPassword);
        } catch (Exception) {
            return response()->json(['success' => false, 'message' => '注册请求无效'], 400);
        }

        User::create([
            'email' => $request->input('email'),
            'password_hash' => $passwordHash,
        ]);

        return response()->json(['success' => true]);
    }

    public function login(Request $request): JsonResponse
    {
        try {
            $hashedPassword = $this->resolvePassword($request);
        } catch (Exception) {
            return response()->json(['success' => false, 'message' => '登录请求无效'], 400);
        }

        $user = User::where('username', $request->input('username'))->first();
        if ($user === null || !$this->passwordService->verifyPassword($user->password_hash, $hashedPassword)) {
            return response()->json(['success' => false, 'message' => '账号或密码错误'], 401);
        }

        // 此处生成认证 token 并返回
        return response()->json(['success' => true]);
    }

    private function resolvePassword(Request $request): string
    {
        $payload = $request->validate([
            'password' => 'required|array',
            'password.encryptedAesKey' => 'required|string',
            'password.encryptedData' => 'required|string',
            'password.iv' => 'required|string',
        ]);

        return $this->passwordService->resolvePassword($payload['password']);
    }
}
```

</TabItem>
</Tabs>

</TabItem>
<TabItem value="password-aspnet" label="ASP.NET Core">

:::info[依赖安装]
```bash
dotnet add package Konscious.Security.Cryptography.Argon2
dotnet add package StackExchange.Redis
```

.NET 标准库未提供 Argon2，示例使用 `Konscious.Security.Cryptography.Argon2`，该库不输出 PHC 格式，需按 `$argon2id$v=19$m=19456,t=2,p=1$盐$哈希` 的结构自行拼接。使用前需在 `Program.cs` 中注册 `PasswordService` 与 `IUserRepository` 的实现。
:::

<Tabs>
<TabItem value="password-aspnet-service" label="Service">

```csharp
using Konscious.Security.Cryptography;
using StackExchange.Redis;

namespace EncryptionApi.Services
{
    public record PasswordPayload(string Password, long Timestamp, string Nonce);

    public interface IUserRepository
    {
        Task CreateAsync(string email, string passwordHash);

        Task<string?> FindPasswordHashByUsernameAsync(string username);
    }

    public class PasswordService
    {
        private const long MaxClockSkewSeconds = 60;

        private static readonly IDatabase Cache = ConnectionMultiplexer
            .Connect("localhost")
            .GetDatabase();

        private readonly EncryptionService _encryptionService;

        public PasswordService(EncryptionService encryptionService)
        {
            _encryptionService = encryptionService;
        }

        // 解密并校验密码字段，返回可用于 Argon2id 计算的哈希值
        public async Task<string> ResolvePasswordAsync(EncryptedRequest payload)
        {
            var data = _encryptionService.DecryptClientData<PasswordPayload>(
                payload.EncryptedAesKey, payload.EncryptedData, payload.Iv);

            var now = DateTimeOffset.UtcNow.ToUnixTimeSeconds();
            if (Math.Abs(now - data.Timestamp) > MaxClockSkewSeconds)
            {
                throw new InvalidOperationException("请求已过期");
            }

            // NotExists 保证并发下只有一个请求写入成功，写入失败的请求即为重放
            var expiry = TimeSpan.FromSeconds(MaxClockSkewSeconds);
            var isFirstUse = await Cache.StringSetAsync(
                $"password:nonce:{data.Nonce}", "1", expiry, When.NotExists);
            if (!isFirstUse)
            {
                throw new InvalidOperationException("请求重复提交");
            }

            return data.Password;
        }

        public static string HashPassword(string hashedPassword)
        {
            var salt = RandomNumberGenerator.GetBytes(16);
            var hash = ComputeArgon2id(hashedPassword, salt, 19456, 2, 1);
            return $"$argon2id$v=19$m=19456,t=2,p=1${ToPhcBase64(salt)}${ToPhcBase64(hash)}";
        }

        // 按 PHC 串中记录的参数与盐重新计算，再做常量时间比对
        public static bool VerifyPassword(string storedHash, string hashedPassword)
        {
            var parts = storedHash.Split('$', StringSplitOptions.RemoveEmptyEntries);
            var parameters = parts[2]
                .Split(',')
                .Select(item => item.Split('='))
                .ToDictionary(item => item[0], item => int.Parse(item[1]));

            var salt = FromPhcBase64(parts[3]);
            var expectedHash = FromPhcBase64(parts[4]);
            var actualHash = ComputeArgon2id(
                hashedPassword, salt, parameters["m"], parameters["t"], parameters["p"]);

            return CryptographicOperations.FixedTimeEquals(actualHash, expectedHash);
        }

        private static byte[] ComputeArgon2id(
            string hashedPassword, byte[] salt, int memoryKb, int iterations, int parallelism)
        {
            using var argon2 = new Argon2id(Encoding.UTF8.GetBytes(hashedPassword))
            {
                Salt = salt,
                MemorySizeKb = memoryKb,
                Iterations = iterations,
                DegreeOfParallelism = parallelism
            };
            return argon2.GetBytes(32);
        }

        private static string ToPhcBase64(byte[] bytes) => Convert.ToBase64String(bytes).TrimEnd('=');

        private static byte[] FromPhcBase64(string value) =>
            Convert.FromBase64String(value.PadRight(value.Length + (4 - value.Length % 4) % 4, '='));
    }
}
```

</TabItem>
<TabItem value="password-aspnet-controller" label="Controller">

```csharp
using EncryptionApi.Services;
using Microsoft.AspNetCore.Mvc;

namespace EncryptionApi.Controllers
{
    [ApiController]
    [Route("api/auth")]
    public class AuthController : ControllerBase
    {
        private readonly PasswordService _passwordService;
        private readonly IUserRepository _userRepository;

        public AuthController(PasswordService passwordService, IUserRepository userRepository)
        {
            _passwordService = passwordService;
            _userRepository = userRepository;
        }

        [HttpPost("register")]
        public async Task<IActionResult> Register([FromBody] RegisterRequest request)
        {
            string passwordHash;
            try
            {
                var hashedPassword = await _passwordService.ResolvePasswordAsync(request.Password);
                passwordHash = PasswordService.HashPassword(hashedPassword);
            }
            catch (Exception)
            {
                return BadRequest(new { success = false, message = "注册请求无效" });
            }

            await _userRepository.CreateAsync(request.Email, passwordHash);
            return Ok(new { success = true });
        }

        [HttpPost("login")]
        public async Task<IActionResult> Login([FromBody] LoginRequest request)
        {
            string hashedPassword;
            try
            {
                hashedPassword = await _passwordService.ResolvePasswordAsync(request.Password);
            }
            catch (Exception)
            {
                return BadRequest(new { success = false, message = "登录请求无效" });
            }

            var storedHash = await _userRepository.FindPasswordHashByUsernameAsync(request.Username);
            if (storedHash is null || !PasswordService.VerifyPassword(storedHash, hashedPassword))
            {
                return Unauthorized(new { success = false, message = "账号或密码错误" });
            }

            // 此处生成认证 token 并返回
            return Ok(new { success = true });
        }
    }

    public record RegisterRequest(string Email, bool AgreeTerms, EncryptedRequest Password);

    public record LoginRequest(string Username, EncryptedRequest Password, bool Remember);
}
```

</TabItem>
</Tabs>

</TabItem>
</Tabs>

## 性能优化

### 密钥复用策略

- **会话复用（Session Key）：** 高频交互场景应避免每次请求都执行耗时的 RSA 非对称加密，可在会话开始时握手并缓存对称 AES 密钥，在一定生命周期（如 30 分钟）内复用。
- **分块与异步流处理：** 处理大数据量（如超过 5MB 的附件）时不应一次性读入内存；前端使用 Web Workers 在后台线程加密，避免阻塞 UI 主线程，后端采用流式（Stream）解密。

## 安全风险一览

| 风险点 | 业务隐患 | 防范方案 |
|---|---|---|
| **中间人攻击 (MITM)** | 攻击者在握手阶段伪造并下发假的服务器公钥，拦截解密通信内容 | **全站启用 HTTPS**，双向加密仅作为纵深防御 |
| **重放攻击 (Replay)** | 恶意第三方拦截合法密文并重复发送给服务端 | 在加密明文中添加**时间戳（Timestamp）**与**随机序列（Nonce）**，服务端丢弃超出时间窗口（如 1 分钟）或重复使用的请求 |
| **内存及文件缓存泄露** | RSA 私钥在后端容器内存常驻，或直接写入磁盘配置文件 | 生产环境不硬编码私钥，通过环境变量或密钥管理产品（如 HSM、Vault）注入并定期轮换 |
| **IV 密钥复用风险** | 同一 AES 密钥加密不同数据时复用了相同 IV，安全性下降 | 每次加密都应通过安全随机源生成新的 12 字节 IV（前端对应 `crypto.getRandomValues`） |
| **传输哈希被直接使用** | 浏览器端生成的密码哈希值可直接用于登录，泄露后与密码泄露等价 | 哈希值不写入日志，服务端收到后必须再做 Argon2id 才能入库，不得直接保存 |

## 参考资料

- [MDN Web Doc - Web Crypto API](https://developer.mozilla.org/zh-CN/docs/Web/API/Web_Crypto_API)
- [SubtleCrypto API 文档](https://developer.mozilla.org/zh-CN/docs/Web/API/SubtleCrypto)
