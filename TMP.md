# CB-Spider S3 Storage API 가이드

CB-Spider는 AWS S3 호환 Storage API를 제공하여 다양한 클라우드 서비스 프로바이더(CSP)의 Object Storage를 통합 관리할 수 있습니다.

## 🌟 주요 특징

- **Multi-Cloud 지원**: AWS, IBM Cloud, GCP 등 다양한 CSP의 Object Storage 통합 관리
- **AWS S3 호환**: 기존 AWS S3 도구와 SDK 호환성 제공
- **PreSigned URL REST API**: AWS에서 제공하지 않는 PreSigned URL 생성 REST API 제공
- **간편한 인증**: ConnectionName 파라미터로 간단한 인증

## 📋 API 목록

### 🗂️ Bucket 관리 (AWS S3 표준)
| 기능 | HTTP Method | Endpoint | Example |
|------|-------------|----------|---------|
| Bucket 목록 조회 | GET | `/spider/s3` | [📖](#bucket-목록-조회) |
| Bucket 생성 | PUT | `/spider/s3/{bucket-name}` | [📖](#bucket-생성) |
| Bucket 정보 조회 | GET | `/spider/s3/{bucket-name}` | [📖](#bucket-정보-조회) |
| Bucket 존재 확인 | HEAD | `/spider/s3/{bucket-name}` | [📖](#bucket-존재-확인-head) |
| Bucket 위치 조회 | GET | `/spider/s3/{bucket-name}?location` | [📖](#bucket-위치-조회-getbucketlocation) |
| Bucket 삭제 | DELETE | `/spider/s3/{bucket-name}` | [📖](#bucket-삭제) |

### � 객체 관리 (AWS S3 표준)
| 기능 | HTTP Method | Endpoint | Example |
|------|-------------|----------|---------|
| 객체 업로드 (파일) | PUT | `/spider/s3/{bucket-name}/{object-key}` | [📖](#객체-업로드-파일에서) |
| 객체 업로드 (Form) | POST | `/spider/s3/{bucket-name}` | [📖](#객체-업로드-form-데이터) |
| 객체 다운로드 | GET | `/spider/s3/{bucket-name}/{object-key}` | [📖](#객체-다운로드) |
| 객체 정보 조회 | HEAD | `/spider/s3/{bucket-name}/{object-key}` | [📖](#객체-정보-조회-head) |
| 객체 삭제 | DELETE | `/spider/s3/{bucket-name}/{object-key}` | [📖](#객체-삭제) |
| 여러 객체 일괄 삭제 | POST | `/spider/s3/{bucket-name}?delete` | [📖](#여러-객체-일괄-삭제) |

### 📦 멀티파트 업로드 (AWS S3 표준)
| 기능 | HTTP Method | Endpoint | Example |
|------|-------------|----------|---------|
| 멀티파트 업로드 시작 | POST | `/spider/s3/{bucket-name}/{object-key}?uploads` | [📖](#멀티파트-업로드-시작) |
| 멀티파트 파트 업로드 | PUT | `/spider/s3/{bucket-name}/{object-key}?uploadId={id}&partNumber={num}` | [📖](#멀티파트-파트-업로드) |
| 멀티파트 업로드 완료 | POST | `/spider/s3/{bucket-name}/{object-key}?uploadId={id}` | [📖](#멀티파트-업로드-완료) |
| 멀티파트 업로드 중단 | DELETE | `/spider/s3/{bucket-name}/{object-key}?uploadId={id}` | [📖](#멀티파트-업로드-중단) |

### � Versioning 관리 (AWS S3 표준)
| 기능 | HTTP Method | Endpoint | Example |
|------|-------------|----------|---------|
| Bucket Versioning 조회 | GET | `/spider/s3/{bucket-name}?versioning` | [📖](#bucket-versioning-조회) |
| Bucket Versioning 설정 | PUT | `/spider/s3/{bucket-name}?versioning` | [📖](#bucket-versioning-설정) |
| 객체 버전 목록 조회 | GET | `/spider/s3/{bucket-name}?versions` | [📖](#객체-버전-목록-조회) |
| Versioning 객체 삭제 | DELETE | `/spider/s3/{bucket-name}/{object-key}[?versionId=version-id]` | [📖](#versioning-객체-삭제) |

### 🌐 CORS 관리 (AWS S3 표준)
| 기능 | HTTP Method | Endpoint | Example |
|------|-------------|----------|---------|
| Bucket CORS 조회 | GET | `/spider/s3/{bucket-name}?cors` | [📖](#cors-설정-조회) |
| Bucket CORS 설정 | PUT | `/spider/s3/{bucket-name}?cors` | [📖](#cors-설정-적용) |
| Bucket CORS 삭제 | DELETE | `/spider/s3/{bucket-name}?cors` | [📖](#cors-설정-삭제) |

### ⭐ CB-Spider 특별 기능 (비표준)
| 기능 | HTTP Method | Endpoint | Example |
|------|-------------|----------|---------|
| **PreSigned URL 생성 (다운로드)** | **GET** | **`/spider/s3/presigned/{bucket-name}/{object-key}`** | [📖](#presigned-url-생성-다운로드용-🌟) |
| **PreSigned URL 생성 (업로드)** | **GET** | **`/spider/s3/presigned-upload/{bucket-name}/{object-key}`** | [📖](#presigned-url-생성-업로드용-🌟) |
| **강제 버킷 비우기** | **DELETE** | **`/spider/s3/{bucket-name}?empty`** | [📖](#강제-버킷-비우기) |
| **강제 버킷 삭제** | **DELETE** | **`/spider/s3/{bucket-name}?force`** | [📖](#강제-버킷-삭제) |

> 📝 **참고**: ⭐ CB-Spider 특별 기능은 AWS S3 표준이 아닌 CB-Spider만의 고유 기능입니다.

## 🚀 API 사용 예시

---

## 🗂️ Bucket 관리

### Bucket 목록 조회

[↑ API 목록으로 돌아가기](#🗂️-bucket-관리-aws-s3-표준)

#### AWS S3 표준 방법
```bash
curl -X GET "http://localhost:1024/spider/s3" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

#### CB-Spider 표준 방법
```bash
curl -X GET "http://localhost:1024/spider/s3?ConnectionName=aws-config01"
```

**응답 예시:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<ListAllMyBucketsResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
  <Owner>
    <ID>aws-config01</ID>
    <DisplayName>aws-config01</DisplayName>
  </Owner>
  <Buckets>
    <Bucket>
      <Name>spider-test-bucket</Name>
      <CreationDate>2025-07-18T14:11:05Z</CreationDate>
    </Bucket>
    <Bucket>
      <Name>spider-bucket-112</Name>
      <CreationDate>2025-07-18T14:11:26Z</CreationDate>
    </Bucket>
  </Buckets>
</ListAllMyBucketsResult>
```

### Bucket 생성

[↑ API 목록으로 돌아가기](#🗂️-bucket-관리-aws-s3-표준)

#### AWS S3 표준 방법
```bash
curl -X PUT "http://localhost:1024/spider/s3/spider-test-bucket" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

#### CB-Spider 표준 방법
```bash
curl -X PUT "http://localhost:1024/spider/s3/spider-bucket-112?ConnectionName=aws-config01"
```

### Bucket 정보 조회

[↑ API 목록으로 돌아가기](#🗂️-bucket-관리-aws-s3-표준)

#### AWS S3 표준 방법
```bash
curl -X GET "http://localhost:1024/spider/s3/spider-test-bucket" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

#### CB-Spider 표준 방법
```bash
curl -X GET "http://localhost:1024/spider/s3/spider-test-bucket?ConnectionName=aws-config01"
```

**응답 예시:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<ListBucketResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
  <Name>spider-test-bucket</Name>
  <Prefix></Prefix>
  <Marker></Marker>
  <MaxKeys>1000</MaxKeys>
  <IsTruncated>false</IsTruncated>
  <Contents>
    <Key>test-file.txt</Key>
    <LastModified>2025-07-18T14:15:30Z</LastModified>
    <ETag>"d41d8cd98f00b204e9800998ecf8427e"</ETag>
    <Size>1024</Size>
    <StorageClass>STANDARD</StorageClass>
  </Contents>
</ListBucketResult>
```

### Bucket 존재 확인 (HEAD)

[↑ API 목록으로 돌아가기](#🗂️-bucket-관리-aws-s3-표준)

#### AWS S3 표준 방법
```bash
curl -I "http://localhost:1024/spider/s3/spider-test-bucket" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

#### CB-Spider 표준 방법
```bash
curl -I "http://localhost:1024/spider/s3/spider-test-bucket?ConnectionName=aws-config01"
```

**응답 예시:**
```
# 버킷이 존재하는 경우
HTTP/1.1 200 OK
Content-Length: 0
x-amz-bucket-region: ap-southeast-2

# 버킷이 존재하지 않는 경우
HTTP/1.1 404 Not Found
Content-Length: 0

# 접근 권한이 없는 경우
HTTP/1.1 403 Forbidden
Content-Length: 0
```

### Bucket 위치 조회 (GetBucketLocation)

[↑ API 목록으로 돌아가기](#🗂️-bucket-관리-aws-s3-표준)

#### AWS S3 표준 방법
```bash
curl -X GET "http://localhost:1024/spider/s3/spider-test-bucket?location" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

#### CB-Spider 표준 방법
```bash
curl -X GET "http://localhost:1024/spider/s3/spider-test-bucket?location&ConnectionName=aws-config01"
```

**응답 예시:**
```xml
<!-- US East (N. Virginia) 리전의 경우 -->
<?xml version="1.0" encoding="UTF-8"?>
<LocationConstraint xmlns="http://s3.amazonaws.com/doc/2006-03-01/"></LocationConstraint>

<!-- 다른 리전의 경우 -->
<?xml version="1.0" encoding="UTF-8"?>
<LocationConstraint xmlns="http://s3.amazonaws.com/doc/2006-03-01/">ap-southeast-2</LocationConstraint>
```

> **참고**: AWS S3 표준에 따라 US East (N. Virginia) 리전 (us-east-1)의 경우 LocationConstraint가 빈 값으로 반환됩니다. 다른 리전은 해당 리전명이 표시됩니다.

### Bucket 삭제

[↑ API 목록으로 돌아가기](#🗂️-bucket-관리-aws-s3-표준)

#### AWS S3 표준 방법
```bash
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

#### CB-Spider 표준 방법
```bash
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket?ConnectionName=aws-config01"
```

---

## 📁 객체 관리

### 객체 업로드 (파일에서)

[↑ API 목록으로 돌아가기](#📁-객체-관리-aws-s3-표준)

#### AWS S3 표준 방법
```bash
curl -X PUT "http://localhost:1024/spider/s3/spider-test-bucket/test-file.txt" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z" \
  -H "Content-Type: text/plain" \
  -T "local-file.txt"
```

#### CB-Spider 표준 방법
```bash
curl -X PUT "http://localhost:1024/spider/s3/spider-test-bucket/test-file.txt?ConnectionName=aws-config01" \
  -H "Content-Type: text/plain" \
  -T "local-file.txt"
```

### 객체 업로드 (Form 데이터)

[↑ API 목록으로 돌아가기](#📁-객체-관리-aws-s3-표준)

#### AWS S3 표준 방법
```bash
curl -X POST "http://localhost:1024/spider/s3/spider-test-bucket" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z" \
  -F "key=test-form-file.txt" \
  -F "file=@local-file.txt"
```

#### CB-Spider 표준 방법
```bash
curl -X POST "http://localhost:1024/spider/s3/spider-test-bucket?ConnectionName=aws-config01" \
  -F "key=test-form-file.txt" \
  -F "file=@local-file.txt"
```

#### 웹 브라우저에서 HTML Form 사용
```html
<!DOCTYPE html>
<html>
<head>
    <title>CB-Spider S3 파일 업로드</title>
</head>
<body>
    <h2>S3 파일 업로드</h2>
    <form action="http://localhost:1024/spider/s3/spider-test-bucket?ConnectionName=aws-config01" 
          method="POST" 
          enctype="multipart/form-data">
        <div>
            <label for="key">파일명 (Object Key):</label>
            <input type="text" name="key" id="key" value="uploaded-file.txt" required>
        </div>
        <div>
            <label for="file">파일 선택:</label>
            <input type="file" name="file" id="file" required>
        </div>
        <div>
            <button type="submit">업로드</button>
        </div>
    </form>
</body>
</html>
```

> **참고**: 웹 브라우저에서는 CORS 정책에 따라 Cross-Origin 요청이 차단될 수 있습니다. 필요한 경우 [CORS 설정](#bucket-cors-설정-관리)을 참조하세요.

### 객체 다운로드

[↑ API 목록으로 돌아가기](#📁-객체-관리-aws-s3-표준)

#### AWS S3 표준 방법
```bash
curl -X GET "http://localhost:1024/spider/s3/spider-test-bucket/test-file.txt" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z" \
  -o "downloaded-file.txt"
```

#### CB-Spider 표준 방법
```bash
curl -X GET "http://localhost:1024/spider/s3/spider-test-bucket/test-file.txt?ConnectionName=aws-config01" \
  -o "downloaded-file.txt"
```

### 객체 정보 조회 (HEAD)

[↑ API 목록으로 돌아가기](#📁-객체-관리-aws-s3-표준)

#### AWS S3 표준 방법
```bash
curl -I "http://localhost:1024/spider/s3/spider-test-bucket/test-file.txt" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

#### CB-Spider 표준 방법
```bash
curl -I "http://localhost:1024/spider/s3/spider-test-bucket/test-file.txt?ConnectionName=aws-config01"
```

**응답 예시:**
```
HTTP/1.1 200 OK
Content-Length: 1024
Content-Type: text/plain
ETag: "d41d8cd98f00b204e9800998ecf8427e"
Last-Modified: Thu, 18 Jul 2025 14:15:30 GMT
```

### 객체 삭제

[↑ API 목록으로 돌아가기](#📁-객체-관리-aws-s3-표준)

#### AWS S3 표준 방법
```bash
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket/test-file.txt" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

#### CB-Spider 표준 방법
```bash
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket/test-file.txt?ConnectionName=aws-config01"
```

### 여러 객체 일괄 삭제

[↑ API 목록으로 돌아가기](#📁-객체-관리-aws-s3-표준)

한 번의 요청으로 최대 1000개의 객체를 삭제할 수 있습니다.

#### AWS S3 표준 방법
```bash
curl -X POST "http://localhost:1024/spider/s3/spider-test-bucket?delete" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z" \
  -H "Content-Type: application/xml" \
  -d '<?xml version="1.0" encoding="UTF-8"?>
<Delete>
    <Object>
        <Key>file1.txt</Key>
    </Object>
    <Object>
        <Key>file2.jpg</Key>
    </Object>
    <Object>
        <Key>file3.pdf</Key>
    </Object>
</Delete>'
```

#### CB-Spider 표준 방법
```bash
curl -X POST "http://localhost:1024/spider/s3/spider-test-bucket?delete&ConnectionName=aws-config01" \
  -H "Content-Type: application/xml" \
  -d '<?xml version="1.0" encoding="UTF-8"?>
<Delete>
    <Object>
        <Key>file1.txt</Key>
    </Object>
    <Object>
        <Key>file2.jpg</Key>
    </Object>
    <Object>
        <Key>file3.pdf</Key>
    </Object>
</Delete>'
```

**응답 예시:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<DeleteResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Deleted>
        <Key>file1.txt</Key>
    </Deleted>
    <Deleted>
        <Key>file2.jpg</Key>
    </Deleted>
    <Deleted>
        <Key>file3.pdf</Key>
    </Deleted>
</DeleteResult>
```

---

## 📦 멀티파트 업로드

### 멀티파트 업로드 시작

[↑ API 목록으로 돌아가기](#📦-멀티파트-업로드-aws-s3-표준)

#### AWS S3 표준 방법
```bash
curl -X POST "http://localhost:1024/spider/s3/spider-test-bucket/large-file.zip?uploads" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

#### CB-Spider 표준 방법
```bash
curl -X POST "http://localhost:1024/spider/s3/spider-test-bucket/large-file.zip?uploads&ConnectionName=aws-config01"
```

**응답 예시:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<InitiateMultipartUploadResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Bucket>spider-test-bucket</Bucket>
    <Key>large-file.zip</Key>
    <UploadId>VXBsb2FkSWQgZm9yIDZiKgVGhpcyBpcBhbSBtdWx0aXBhcnQgdXBsb2Fk</UploadId>
</InitiateMultipartUploadResult>
```

### 멀티파트 파트 업로드

[↑ API 목록으로 돌아가기](#📦-멀티파트-업로드-aws-s3-표준)

각 파트는 5MB에서 5GB 사이여야 하며, 마지막 파트는 크기 제한이 없습니다.

#### AWS S3 표준 방법
```bash
curl -X PUT "http://localhost:1024/spider/s3/spider-test-bucket/large-file.zip?uploadId=VXBsb2FkSWQgZm9yIDZiKgVGhpcyBpcBhbSBtdWx0aXBhcnQgdXBsb2Fk&partNumber=1" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z" \
  -T "part1.dat"
```

#### CB-Spider 표준 방법
```bash
curl -X PUT "http://localhost:1024/spider/s3/spider-test-bucket/large-file.zip?uploadId=VXBsb2FkSWQgZm9yIDZiKgVGhpcyBpcBhbSBtdWx0aXBhcnQgdXBsb2Fk&partNumber=1&ConnectionName=aws-config01" \
  -T "part1.dat"
```

**응답 헤더 예시:**
```
ETag: "b54357faf0632cce46e942fa68356b38"
```

### 멀티파트 업로드 완료

[↑ API 목록으로 돌아가기](#📦-멀티파트-업로드-aws-s3-표준)

모든 파트 업로드가 완료되면 파트들을 결합하여 최종 객체를 생성합니다.

#### AWS S3 표준 방법
```bash
curl -X POST "http://localhost:1024/spider/s3/spider-test-bucket/large-file.zip?uploadId=VXBsb2FkSWQgZm9yIDZiKgVGhpcyBpcBhbSBtdWx0aXBhcnQgdXBsb2Fk" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z" \
  -H "Content-Type: application/xml" \
  -d '<?xml version="1.0" encoding="UTF-8"?>
<CompleteMultipartUpload>
    <Part>
        <PartNumber>1</PartNumber>
        <ETag>"b54357faf0632cce46e942fa68356b38"</ETag>
    </Part>
    <Part>
        <PartNumber>2</PartNumber>
        <ETag>"a54357faf0632cce46e942fa68356b39"</ETag>
    </Part>
</CompleteMultipartUpload>'
```

#### CB-Spider 표준 방법
```bash
curl -X POST "http://localhost:1024/spider/s3/spider-test-bucket/large-file.zip?uploadId=VXBsb2FkSWQgZm9yIDZiKgVGhpcyBpcBhbSBtdWx0aXBhcnQgdXBsb2Fk&ConnectionName=aws-config01" \
  -H "Content-Type: application/xml" \
  -d '<?xml version="1.0" encoding="UTF-8"?>
<CompleteMultipartUpload>
    <Part>
        <PartNumber>1</PartNumber>
        <ETag>"b54357faf0632cce46e942fa68356b38"</ETag>
    </Part>
    <Part>
        <PartNumber>2</PartNumber>
        <ETag>"a54357faf0632cce46e942fa68356b39"</ETag>
    </Part>
</CompleteMultipartUpload>'
```

**응답 예시:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<CompleteMultipartUploadResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Location>https://spider-test-bucket.s3.ap-southeast-2.amazonaws.com/large-file.zip</Location>
    <Bucket>spider-test-bucket</Bucket>
    <Key>large-file.zip</Key>
    <ETag>"3858f62230ac3c915f300c664312c11f-2"</ETag>
</CompleteMultipartUploadResult>
```

### 멀티파트 업로드 중단

[↑ API 목록으로 돌아가기](#📦-멀티파트-업로드-aws-s3-표준)

업로드를 취소하고 업로드된 파트들을 삭제합니다.

#### AWS S3 표준 방법
```bash
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket/large-file.zip?uploadId=VXBsb2FkSWQgZm9yIDZiKgVGhpcyBpcBhbSBtdWx0aXBhcnQgdXBsb2Fk" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

#### CB-Spider 표준 방법
```bash
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket/large-file.zip?uploadId=VXBsb2FkSWQgZm9yIDZiKgVGhpcyBpcBhbSBtdWx0aXBhcnQgdXBsb2Fk&ConnectionName=aws-config01"
```

---

## 🔄 Versioning 관리

### Bucket Versioning 조회

[↑ API 목록으로 돌아가기](#🔄-versioning-관리-aws-s3-표준)

#### AWS S3 표준 방법
```bash
curl -X GET "http://localhost:1024/spider/s3/spider-test-bucket?versioning" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

#### CB-Spider 표준 방법
```bash
curl -X GET "http://localhost:1024/spider/s3/spider-test-bucket?versioning&ConnectionName=aws-config01"
```

**응답 예시:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<VersioningConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Status>Enabled</Status>
</VersioningConfiguration>
```

### Bucket Versioning 설정

[↑ API 목록으로 돌아가기](#🔄-versioning-관리-aws-s3-표준)

#### AWS S3 표준 방법
```bash
curl -X PUT "http://localhost:1024/spider/s3/spider-test-bucket?versioning" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z" \
  -H "Content-Type: application/xml" \
  -d '<?xml version="1.0" encoding="UTF-8"?>
<VersioningConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Status>Enabled</Status>
</VersioningConfiguration>'
```

#### CB-Spider 표준 방법
```bash
curl -X PUT "http://localhost:1024/spider/s3/spider-test-bucket?versioning&ConnectionName=aws-config01" \
  -H "Content-Type: application/xml" \
  -d '<?xml version="1.0" encoding="UTF-8"?>
<VersioningConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Status>Enabled</Status>
</VersioningConfiguration>'
```

### 객체 버전 목록 조회

[↑ API 목록으로 돌아가기](#🔄-versioning-관리-aws-s3-표준)

#### AWS S3 표준 방법
```bash
curl -X GET "http://localhost:1024/spider/s3/spider-test-bucket?versions" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

#### CB-Spider 표준 방법
```bash
curl -X GET "http://localhost:1024/spider/s3/spider-test-bucket?versions&ConnectionName=aws-config01"
```

**응답 예시:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<ListVersionsResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
  <Name>spider-test-bucket</Name>
  <Prefix></Prefix>
  <KeyMarker></KeyMarker>
  <VersionIdMarker></VersionIdMarker>
  <MaxKeys>1000</MaxKeys>
  <IsTruncated>false</IsTruncated>
  <Version>
    <Key>test-file.txt</Key>
    <VersionId>null</VersionId>
    <IsLatest>true</IsLatest>
    <LastModified>2025-07-18T14:15:30Z</LastModified>
    <ETag>"d41d8cd98f00b204e9800998ecf8427e"</ETag>
    <Size>1024</Size>
    <StorageClass>STANDARD</StorageClass>
  </Version>
</ListVersionsResult>
```

### Versioning 객체 삭제

[↑ API 목록으로 돌아가기](#🔄-versioning-관리-aws-s3-표준)

Versioning이 활성화된 버킷에서는 객체 삭제 방식이 다릅니다. 기존 DELETE API를 사용하되 `versionId` 파라미터로 동작을 제어합니다.

#### 일반 삭제 (Delete Marker 생성)

**AWS S3 표준 방법:**
```bash
# 객체 삭제 (delete marker 생성, 실제로는 숨김 처리)
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket/test-file.txt" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

**CB-Spider 표준 방법:**
```bash
# 객체 삭제 (delete marker 생성, 실제로는 숨김 처리)
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket/test-file.txt?ConnectionName=aws-config01"
```

#### 특정 버전 완전 삭제

**AWS S3 표준 방법:**
```bash
# 특정 버전 영구 삭제
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket/test-file.txt?versionId=version-id-123" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

**CB-Spider 표준 방법:**
```bash
# 특정 버전 영구 삭제
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket/test-file.txt?ConnectionName=aws-config01&versionId=version-id-123"
```

#### Delete Marker 삭제 (객체 복원)

**AWS S3 표준 방법:**
```bash
# Delete marker 삭제하여 객체 복원
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket/test-file.txt?versionId=null" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

**CB-Spider 표준 방법:**
```bash
# Delete marker 삭제하여 객체 복원
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket/test-file.txt?ConnectionName=aws-config01&versionId=null"
```

**삭제 응답 예시:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<DeleteResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Deleted>
        <Key>test-file.txt</Key>
        <VersionId>version-id-123</VersionId>
        <DeleteMarker>true</DeleteMarker>
        <DeleteMarkerVersionId>delete-marker-version-id</DeleteMarkerVersionId>
    </Deleted>
</DeleteResult>
```

## 🎯 멀티파트 업로드 (대용량 파일) �

#### AWS S3 표준 방법
```bash
# AWS S3에는 presigned URL 생성 REST API가 없음 (SDK에서만 가능)
# aws s3 presign s3://spider-test-bucket/test-file.txt --expires-in 3600
```

#### CB-Spider 표준 방법 (고유 기능)
```bash
curl -X GET "http://localhost:1024/spider/s3/presigned/spider-test-bucket/test-file.txt?ConnectionName=aws-config01&expires=3600"
```

**응답 예시:**
```json
{
  "presigned_url": "https://spider-test-bucket.s3.ap-southeast-2.amazonaws.com/test-file.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIA...&X-Amz-Date=20250903T120000Z&X-Amz-Expires=3600&X-Amz-SignedHeaders=host&X-Amz-Signature=abc123..."
}
```

### PreSigned URL 생성 (업로드용) 🌟

#### AWS S3 표준 방법
```bash
# AWS S3에는 presigned URL 생성 REST API가 없음 (SDK에서만 가능)
# aws s3 presign s3://spider-test-bucket/upload-file.txt --expires-in 3600 --method PUT
```

#### CB-Spider 표준 방법 (고유 기능)
```bash
curl -X GET "http://localhost:1024/spider/s3/presigned-upload/spider-test-bucket/upload-file.txt?ConnectionName=aws-config01&expires=3600"
```

**응답 예시:**
```json
{
  "presigned_url": "https://spider-test-bucket.s3.ap-southeast-2.amazonaws.com/upload-file.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIA...&X-Amz-Date=20250903T120000Z&X-Amz-Expires=3600&X-Amz-SignedHeaders=host&X-Amz-Signature=def456..."
}
```

### 16. AWS S3 표준 PreSigned URL 사용 🆕

CB-Spider는 AWS S3 표준 PreSigned URL 형식도 지원합니다.

#### 다운로드 (GET)
```bash
curl -X GET "http://localhost:1024/spider/s3/spider-test-bucket/test-file.txt?ConnectionName=aws-config01&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIA...&X-Amz-Date=20250903T120000Z&X-Amz-Expires=3600&X-Amz-SignedHeaders=host&X-Amz-Signature=abc123..." \
  -o "downloaded-file.txt"
```

#### 업로드 (PUT)
```bash
curl -X PUT "http://localhost:1024/spider/s3/spider-test-bucket/upload-file.txt?ConnectionName=aws-config01&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIA...&X-Amz-Date=20250903T120000Z&X-Amz-Expires=3600&X-Amz-SignedHeaders=host&X-Amz-Signature=def456..." \
  -T "local-upload-file.txt"
```

## � 멀티파트 업로드 (대용량 파일) 🆕

멀티파트 업로드는 대용량 파일(100MB 이상)을 여러 조각으로 나누어 병렬 업로드할 수 있는 AWS S3 표준 기능입니다.

### 17. 멀티파트 업로드 시작

#### AWS S3 표준 방법
```bash
curl -X POST "http://localhost:1024/spider/s3/spider-test-bucket/large-file.zip?uploads" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

#### CB-Spider 표준 방법
```bash
curl -X POST "http://localhost:1024/spider/s3/spider-test-bucket/large-file.zip?uploads&ConnectionName=aws-config01"
```

**응답 예시:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<InitiateMultipartUploadResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Bucket>spider-test-bucket</Bucket>
    <Key>large-file.zip</Key>
    <UploadId>VXBsb2FkSWQgZm9yIDZiKgVGhpcyBpcBhbSBtdWx0aXBhcnQgdXBsb2Fk</UploadId>
</InitiateMultipartUploadResult>
```

### 15. 멀티파트 파트 업로드

각 파트는 5MB에서 5GB 사이여야 하며, 마지막 파트는 크기 제한이 없습니다.

#### AWS S3 표준 방법
```bash
curl -X PUT "http://localhost:1024/spider/s3/spider-test-bucket/large-file.zip?uploadId=VXBsb2FkSWQgZm9yIDZiKgVGhpcyBpcBhbSBtdWx0aXBhcnQgdXBsb2Fk&partNumber=1" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z" \
  -T "part1.dat"
```

#### CB-Spider 표준 방법
```bash
curl -X PUT "http://localhost:1024/spider/s3/spider-test-bucket/large-file.zip?uploadId=VXBsb2FkSWQgZm9yIDZiKgVGhpcyBpcBhbSBtdWx0aXBhcnQgdXBsb2Fk&partNumber=1&ConnectionName=aws-config01" \
  -T "part1.dat"
```

**응답 헤더 예시:**
```
ETag: "b54357faf0632cce46e942fa68356b38"
```

### 16. 멀티파트 업로드 완료

모든 파트 업로드가 완료되면 파트들을 결합하여 최종 객체를 생성합니다.

#### AWS S3 표준 방법
```bash
curl -X POST "http://localhost:1024/spider/s3/spider-test-bucket/large-file.zip?uploadId=VXBsb2FkSWQgZm9yIDZiKgVGhpcyBpcBhbSBtdWx0aXBhcnQgdXBsb2Fk" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z" \
  -H "Content-Type: application/xml" \
  -d '<?xml version="1.0" encoding="UTF-8"?>
<CompleteMultipartUpload>
    <Part>
        <PartNumber>1</PartNumber>
        <ETag>"b54357faf0632cce46e942fa68356b38"</ETag>
    </Part>
    <Part>
        <PartNumber>2</PartNumber>
        <ETag>"a54357faf0632cce46e942fa68356b39"</ETag>
    </Part>
</CompleteMultipartUpload>'
```

#### CB-Spider 표준 방법
```bash
curl -X POST "http://localhost:1024/spider/s3/spider-test-bucket/large-file.zip?uploadId=VXBsb2FkSWQgZm9yIDZiKgVGhpcyBpcBhbSBtdWx0aXBhcnQgdXBsb2Fk&ConnectionName=aws-config01" \
  -H "Content-Type: application/xml" \
  -d '<?xml version="1.0" encoding="UTF-8"?>
<CompleteMultipartUpload>
    <Part>
        <PartNumber>1</PartNumber>
        <ETag>"b54357faf0632cce46e942fa68356b38"</ETag>
    </Part>
    <Part>
        <PartNumber>2</PartNumber>
        <ETag>"a54357faf0632cce46e942fa68356b39"</ETag>
    </Part>
</CompleteMultipartUpload>'
```

**응답 예시:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<CompleteMultipartUploadResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Location>https://spider-test-bucket.s3.ap-southeast-2.amazonaws.com/large-file.zip</Location>
    <Bucket>spider-test-bucket</Bucket>
    <Key>large-file.zip</Key>
    <ETag>"3858f62230ac3c915f300c664312c11f-2"</ETag>
</CompleteMultipartUploadResult>
```

### 20. 멀티파트 업로드 중단

업로드를 취소하고 업로드된 파트들을 삭제합니다.

#### AWS S3 표준 방법
```bash
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket/large-file.zip?uploadId=VXBsb2FkSWQgZm9yIDZiKgVGhpcyBpcBhbSBtdWx0aXBhcnQgdXBsb2Fk" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

#### CB-Spider 표준 방법
```bash
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket/large-file.zip?uploadId=VXBsb2FkSWQgZm9yIDZiKgVGhpcyBpcBhbSBtdWx0aXBhcnQgdXBsb2Fk&ConnectionName=aws-config01"
```

### 21. 여러 객체 일괄 삭제

한 번의 요청으로 최대 1000개의 객체를 삭제할 수 있습니다.

#### AWS S3 표준 방법
```bash
curl -X POST "http://localhost:1024/spider/s3/spider-test-bucket?delete" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z" \
  -H "Content-Type: application/xml" \
  -d '<?xml version="1.0" encoding="UTF-8"?>
<Delete>
    <Object>
        <Key>file1.txt</Key>
    </Object>
    <Object>
        <Key>file2.jpg</Key>
    </Object>
    <Object>
        <Key>file3.pdf</Key>
    </Object>
</Delete>'
```

#### CB-Spider 표준 방법
```bash
curl -X POST "http://localhost:1024/spider/s3/spider-test-bucket?delete&ConnectionName=aws-config01" \
  -H "Content-Type: application/xml" \
  -d '<?xml version="1.0" encoding="UTF-8"?>
<Delete>
    <Object>
        <Key>file1.txt</Key>
    </Object>
    <Object>
        <Key>file2.jpg</Key>
    </Object>
    <Object>
        <Key>file3.pdf</Key>
    </Object>
</Delete>'
```

**응답 예시:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<DeleteResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Deleted>
        <Key>file1.txt</Key>
    </Deleted>
    <Deleted>
        <Key>file2.jpg</Key>
    </Deleted>
    <Deleted>
        <Key>file3.pdf</Key>
    </Deleted>
</DeleteResult>
```

### 🎯 멀티파트 업로드 장점

- **대용량 파일 지원**: 최대 5TB 파일 업로드 가능
- **병렬 처리**: 여러 파트를 동시에 업로드하여 속도 향상
- **재시도 가능**: 실패한 파트만 다시 업로드
- **진행률 추적**: 파트별 업로드 상태 모니터링 가능
- **네트워크 효율성**: 불안정한 네트워크 환경에서도 안정적 업로드

## �📝 파라미터 설명

### 공통 파라미터

| 파라미터 | 설명 | 필수 여부 | 예시 |
|----------|------|-----------|------|
| `ConnectionName` | CB-Spider에 등록된 연결 설정 이름 | 필수 | `aws-config01` |
| `expires` | PreSigned URL 만료 시간 (초) | 선택 | `3600` (1시간) |

### 멀티파트 업로드 파라미터

| 파라미터 | 설명 | 필수 여부 | 예시 |
|----------|------|-----------|------|
| `uploads` | 멀티파트 업로드 시작 | 시작 시 필수 | - |
| `uploadId` | 멀티파트 업로드 ID | 파트 업로드/완료/중단 시 필수 | `VXBsb2FkSWQgZm9y...` |
| `partNumber` | 파트 번호 (1~10000) | 파트 업로드 시 필수 | `1`, `2`, `3` |
| `delete` | 여러 객체 일괄 삭제 | 일괄 삭제 시 필수 | - |

### AWS S3 표준 인증 헤더

| 헤더 | 설명 | 예시 |
|------|------|------|
| `Authorization` | AWS Signature V4 인증 정보 | `AWS4-HMAC-SHA256 Credential=...` |
| `x-amz-date` | 요청 시간 (ISO 8601) | `20250903T120000Z` |

## 🔧 설정 방법

CB-Spider S3 API를 사용하기 전에 연결 설정을 등록해야 합니다:

```bash
# 1. 자격 증명 등록
curl -X POST "http://localhost:1024/spider/credential" \
  -H "Content-Type: application/json" \
  -d '{
    "CredentialName": "aws-credential01",
    "ProviderName": "AWS",
    "KeyValueInfoList": [
      {"Key": "AccessKey", "Value": "YOUR_ACCESS_KEY"},
      {"Key": "SecretKey", "Value": "YOUR_SECRET_KEY"}
    ]
  }'

# 2. 리전 등록
curl -X POST "http://localhost:1024/spider/region" \
  -H "Content-Type: application/json" \
  -d '{
    "RegionName": "aws-sydney",
    "ProviderName": "AWS",
    "KeyValueInfoList": [
      {"Key": "Region", "Value": "ap-southeast-2"}
    ]
  }'

# 3. 연결 설정 등록
curl -X POST "http://localhost:1024/spider/connectionconfig" \
  -H "Content-Type: application/json" \
  -d '{
    "ConfigName": "aws-config01",
    "ProviderName": "AWS",
    "DriverName": "aws-driver01",
    "CredentialName": "aws-credential01",
    "RegionName": "aws-sydney"
  }'
```

---

## 🌐 CORS 관리

CORS (Cross-Origin Resource Sharing) 설정을 통해 웹 브라우저에서 다른 도메인의 S3 리소스에 접근할 수 있도록 허용할 수 있습니다.

### CORS 설정 조회

[↑ API 목록으로 돌아가기](#🌐-cors-관리-aws-s3-표준)

**AWS S3 표준 방법:**
```bash
curl -X GET "http://localhost:1024/spider/s3/spider-test-bucket?cors" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

**CB-Spider 표준 방법:**
```bash
curl -X GET "http://localhost:1024/spider/s3/spider-test-bucket?cors&ConnectionName=aws-config01"
```

**응답 예시:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <CORSRule>
        <AllowedOrigin>*</AllowedOrigin>
        <AllowedMethod>GET</AllowedMethod>
        <AllowedMethod>PUT</AllowedMethod>
        <AllowedMethod>POST</AllowedMethod>
        <AllowedMethod>DELETE</AllowedMethod>
        <AllowedMethod>HEAD</AllowedMethod>
        <AllowedHeader>*</AllowedHeader>
        <ExposeHeader>ETag</ExposeHeader>
        <ExposeHeader>x-amz-server-side-encryption</ExposeHeader>
        <ExposeHeader>x-amz-request-id</ExposeHeader>
        <ExposeHeader>x-amz-id-2</ExposeHeader>
        <MaxAgeSeconds>3600</MaxAgeSeconds>
    </CORSRule>
</CORSConfiguration>
```

### CORS 설정 적용

[↑ API 목록으로 돌아가기](#🌐-cors-관리-aws-s3-표준)

**AWS S3 표준 방법:**
```bash
curl -X PUT "http://localhost:1024/spider/s3/spider-test-bucket?cors" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z" \
  -H "Content-Type: application/xml" \
  -d '<?xml version="1.0" encoding="UTF-8"?>
<CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <CORSRule>
        <AllowedOrigin>https://example.com</AllowedOrigin>
        <AllowedOrigin>https://app.example.com</AllowedOrigin>
        <AllowedMethod>GET</AllowedMethod>
        <AllowedMethod>PUT</AllowedMethod>
        <AllowedMethod>POST</AllowedMethod>
        <AllowedHeader>Content-Type</AllowedHeader>
        <AllowedHeader>Authorization</AllowedHeader>
        <ExposeHeader>ETag</ExposeHeader>
        <MaxAgeSeconds>1800</MaxAgeSeconds>
    </CORSRule>
</CORSConfiguration>'
```

**CB-Spider 표준 방법:**
```bash
curl -X PUT "http://localhost:1024/spider/s3/spider-test-bucket?cors&ConnectionName=aws-config01" \
  -H "Content-Type: application/xml" \
  -d '<?xml version="1.0" encoding="UTF-8"?>
<CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <CORSRule>
        <AllowedOrigin>https://example.com</AllowedOrigin>
        <AllowedOrigin>https://app.example.com</AllowedOrigin>
        <AllowedMethod>GET</AllowedMethod>
        <AllowedMethod>PUT</AllowedMethod>
        <AllowedMethod>POST</AllowedMethod>
        <AllowedHeader>Content-Type</AllowedHeader>
        <AllowedHeader>Authorization</AllowedHeader>
        <ExposeHeader>ETag</ExposeHeader>
        <MaxAgeSeconds>1800</MaxAgeSeconds>
    </CORSRule>
</CORSConfiguration>'
```

### CORS 설정 삭제

[↑ API 목록으로 돌아가기](#🌐-cors-관리-aws-s3-표준)

**AWS S3 표준 방법:**
```bash
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket?cors" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=aws-config01/20250903/ap-southeast-2/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=example-signature" \
  -H "x-amz-date: 20250903T120000Z"
```

**CB-Spider 표준 방법:**
```bash
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket?cors&ConnectionName=aws-config01"
```

### CORS 설정 요소 설명

| 요소 | 설명 | 예시 |
|------|------|------|
| `AllowedOrigin` | 허용할 도메인 | `https://example.com`, `*` |
| `AllowedMethod` | 허용할 HTTP 메서드 | `GET`, `PUT`, `POST`, `DELETE`, `HEAD` |
| `AllowedHeader` | 허용할 요청 헤더 | `Content-Type`, `Authorization`, `*` |
| `ExposeHeader` | 브라우저에 노출할 응답 헤더 | `ETag`, `x-amz-request-id` |
| `MaxAgeSeconds` | 브라우저 캐시 시간 (초) | `3600` (1시간) |

### CORS 설정 예시

#### 개발 환경용 (모든 도메인 허용)
```xml
<CORSConfiguration>
    <CORSRule>
        <AllowedOrigin>*</AllowedOrigin>
        <AllowedMethod>GET</AllowedMethod>
        <AllowedMethod>PUT</AllowedMethod>
        <AllowedMethod>POST</AllowedMethod>
        <AllowedMethod>DELETE</AllowedMethod>
        <AllowedMethod>HEAD</AllowedMethod>
        <AllowedHeader>*</AllowedHeader>
        <ExposeHeader>ETag</ExposeHeader>
        <MaxAgeSeconds>3600</MaxAgeSeconds>
    </CORSRule>
</CORSConfiguration>
```

#### 프로덕션 환경용 (특정 도메인만 허용)
```xml
<CORSConfiguration>
    <CORSRule>
        <AllowedOrigin>https://myapp.com</AllowedOrigin>
        <AllowedOrigin>https://www.myapp.com</AllowedOrigin>
        <AllowedMethod>GET</AllowedMethod>
        <AllowedMethod>PUT</AllowedMethod>
        <AllowedMethod>POST</AllowedMethod>
        <AllowedHeader>Content-Type</AllowedHeader>
        <AllowedHeader>Authorization</AllowedHeader>
        <AllowedHeader>x-amz-content-sha256</AllowedHeader>
        <ExposeHeader>ETag</ExposeHeader>
        <ExposeHeader>x-amz-server-side-encryption</ExposeHeader>
        <MaxAgeSeconds>1800</MaxAgeSeconds>
    </CORSRule>
</CORSConfiguration>
```

---

## ⭐ CB-Spider 특별 기능

CB-Spider는 AWS S3 표준 API 외에 개발 및 관리 편의성을 위한 특별 기능을 제공합니다.

### PreSigned URL 생성 (다운로드용) 🌟

[↑ API 목록으로 돌아가기](#⭐-cb-spider-특별-기능-비표준)

AWS S3에는 PreSigned URL 생성 REST API가 없지만, CB-Spider는 REST API로 직접 생성할 수 있습니다.

> ⚠️ **주의**: 이 기능은 AWS S3 표준이 아닌 CB-Spider 고유 기능입니다.

```bash
curl -X GET "http://localhost:1024/spider/s3/presigned/spider-test-bucket/test-file.txt?ConnectionName=aws-config01&expires=3600"
```

**응답 예시:**
```json
{
  "presigned_url": "https://spider-test-bucket.s3.ap-southeast-2.amazonaws.com/test-file.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIA...&X-Amz-Date=20250903T120000Z&X-Amz-Expires=3600&X-Amz-SignedHeaders=host&X-Amz-Signature=abc123..."
}
```

### PreSigned URL 생성 (업로드용) 🌟

[↑ API 목록으로 돌아가기](#⭐-cb-spider-특별-기능-비표준)

업로드용 PreSigned URL도 REST API로 쉽게 생성할 수 있습니다.

> ⚠️ **주의**: 이 기능은 AWS S3 표준이 아닌 CB-Spider 고유 기능입니다.

```bash
curl -X GET "http://localhost:1024/spider/s3/presigned-upload/spider-test-bucket/upload-file.txt?ConnectionName=aws-config01&expires=3600"
```

**응답 예시:**
```json
{
  "presigned_url": "https://spider-test-bucket.s3.ap-southeast-2.amazonaws.com/upload-file.txt?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIA...&X-Amz-Date=20250903T120000Z&X-Amz-Expires=3600&X-Amz-SignedHeaders=host&X-Amz-Signature=def456..."
}
```

### 강제 버킷 비우기

[↑ API 목록으로 돌아가기](#⭐-cb-spider-특별-기능-비표준)

버킷 내의 모든 객체(버전 포함)를 강제로 삭제하되 버킷은 유지합니다.

> ⚠️ **주의**: 이 기능은 AWS S3 표준이 아닌 CB-Spider 고유 기능입니다.

#### 쿼리 파라미터 방식
```bash
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket?empty&ConnectionName=aws-config01"
```

#### 헤더 방식
```bash
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket?ConnectionName=aws-config01" \
  -H "X-Force-Empty: true"
```

**응답:**
```
HTTP/1.1 204 No Content
```

### 강제 버킷 삭제

[↑ API 목록으로 돌아가기](#⭐-cb-spider-특별-기능-비표준)

버킷 내의 모든 객체를 삭제한 후 버킷까지 완전히 삭제합니다.

> ⚠️ **주의**: 이 기능은 AWS S3 표준이 아닌 CB-Spider 고유 기능입니다.

#### 쿼리 파라미터 방식
```bash
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket?force&ConnectionName=aws-config01"
```

#### 헤더 방식
```bash
curl -X DELETE "http://localhost:1024/spider/s3/spider-test-bucket?ConnectionName=aws-config01" \
  -H "X-Force-Delete: true"
```

**응답:**
```
HTTP/1.1 204 No Content
```

### 🎯 특별 기능의 장점

#### PreSigned URL REST API
- **REST API 지원**: AWS S3에서는 SDK로만 가능한 PreSigned URL 생성을 REST API로 제공
- **통합성**: 다른 CB-Spider API와 동일한 방식으로 사용 가능
- **편의성**: 별도의 SDK 설치 없이 HTTP 요청으로 바로 사용
- **일관성**: ConnectionName 파라미터로 통일된 인증 방식

#### 강제 작업 기능
- **빠른 정리**: 개발/테스트 환경에서 버킷을 빠르게 정리
- **편의성**: 여러 단계의 삭제 과정을 한 번에 처리
- **안전성**: 명시적 파라미터나 헤더가 있어야만 동작
- **완전성**: 버전 관리된 객체까지 모두 정리

### ⚠️ 사용 시 주의사항

- **비가역적**: 삭제된 데이터는 복구할 수 없습니다
- **비표준**: AWS S3 표준 API가 아니므로 다른 S3 호환 서비스에서는 지원되지 않을 수 있습니다
- **용도**: 주로 개발, 테스트, 관리 목적으로 사용하세요
- **프로덕션**: 프로덕션 환경에서는 신중하게 사용하세요

## 🎯 CB-Spider S3 API의 장점

1. **Multi-Cloud 지원**: 하나의 API로 AWS, IBM Cloud, GCP 등 다양한 CSP 관리
2. **간편한 인증**: 복잡한 AWS Signature V4 대신 ConnectionName 파라미터 사용
3. **PreSigned URL REST API**: AWS에서 제공하지 않는 기능을 REST API로 제공
4. **호환성**: 기존 AWS S3 도구와 SDK와의 호환성 유지
5. **중앙 관리**: 자격 증명과 설정의 중앙 집중 관리

## 🔗 관련 링크

- [CB-Spider 공식 문서](https://github.com/cloud-barista/cb-spider)
- [AWS S3 API 참조](https://docs.aws.amazon.com/AmazonS3/latest/API/)
- [AdminWeb 사용 가이드](http://localhost:1024/spider/adminweb)
