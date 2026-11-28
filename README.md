# AWS PDF Retrieval Comparison

面向 PDF 的事件驱动文档处理与检索对比应用，比较固定长度和段落感知两种分块策略，展示处理耗时、块数量、平均长度与 Top-K 检索结果。

## 项目背景与个人工作

COMP5349 Cloud Computing 课程实践，由韦京良独立完成应用代码、AWS 配置部署、双队列 Worker、实验与报告。作者已确认独立完成；原 README 的 starter-code 表述已更正。

## Architecture

```mermaid
flowchart LR
 Web[Flask upload] --> S3
 S3 --> SNS[S3 notification fan-out / SNS]
 SNS --> Q1[SQS fixed-size queue]
 SNS --> Q2[SQS paragraph queue]
 Q1 --> W1[Fixed-size worker]
 Q2 --> W2[Paragraph-aware worker]
 W1 --> DB[(PostgreSQL)]
 W2 --> DB
 DB --> Compare[TF-IDF retrieval comparison]
```

S3、通知路由、SQS、数据库与部署机器需由使用者配置。代码使用 boto3 调用 S3/SQS，不会自动创建整套 AWS 基础设施。

## 技术设计与取舍

- 上传与文本处理解耦，两条队列分别消费同一文档，独立记录策略状态。
- PostgreSQL 保存文档、processing runs、chunks、queries 和 results，支持处理状态及实验结果追踪。
- Worker 使用事务写入分块与完成状态；遇到数据库死锁进行有界重试；失败保留状态、成功后删除 SQS 消息。
- 固定长度分块默认 1000 字符、200 字符重叠；段落策略按段落组合，目标上限 1200 字符，超长单段仍可能超过上限。
- 检索采用 TF-IDF 与余弦相似度，而非向量数据库或 embedding 模型。当前没有 LLM 回答生成，准确定位为 RAG 前置检索实验。

## 验证与边界

本次发布验证包括 Python 语法、分块边界、策略选择，以及直接和 SNS 包装的 S3 事件解码；未重新部署付费 AWS 资源或复测 TF-IDF 评分。当前不宣称 exactly-once 消费、生产高可用、语义检索或完整知识库问答。实验结论应结合真实报告及具体 PDF/查询，仓库不编造准确率或吞吐数据。

## Files

`app.py` Web 与对比页面；`worker_common.py` 消费与事务；两种 worker 入口；`rag.py` 提取/分块/检索；`db.py` 与 `schema.sql` 数据模型；`config.py` 环境配置。


## Environment Variables

Set these environment variables before running the web app or workers:

```sh
export AWS_REGION=us-east-1
export S3_BUCKET_NAME=your-s3-bucket-name
export FIXED_SIZE_QUEUE_URL=https://sqs.us-east-1.amazonaws.com/YOUR_ACCOUNT/fixed-size-queue
export PARAGRAPH_AWARE_QUEUE_URL=https://us-east-1.amazonaws.com/YOUR_ACCOUNT/paragraph-aware-queue
export DATABASE_URL='postgresql://app_user:password@your-rds-endpoint.ap-southeast-2.rds.amazonaws.com:5432/pdf_rag'
```

Optional settings:

```sh
export MAX_FILE_SIZE_MB=5
export SQS_WAIT_TIME_SECONDS=20
export SQS_VISIBILITY_TIMEOUT=300
```

`app.py` requires `S3_BUCKET_NAME` and `DATABASE_URL`. The worker scripts need
all required variables because they need both S3 and SQS access.

## Install Dependencies
On EC2, copy the code to the instance first. 
Run this on each machine where you will run the web app or workers:

```sh
python3 -m pip install -r requirements.txt
```


## Run the Web App

On the web machine:

```sh
source your-env-file.sh
python3 app.py
```

The app listens on port `5000`:

```text
http://WEB_INSTANCE_PUBLIC_IP:5000
```

When `app.py` starts, it calls `init_db()` and creates the required tables if
they do not already exist.

## Run the Workers

On the worker machine, start each worker in a separate terminal session.

Fixed-size worker:

```sh

source your-env-file.sh
python3 -u worker_fixed_size.py
```

Paragraph-aware worker:

```sh
source your-env-file.sh
python3 -u worker_paragraph_aware.py
```

The workers run continuously. Leave both terminals open while testing.

## Test the Application

1. Open the web app in your browser.
2. Upload a PDF.
3. Confirm that the PDF appears under `uploads/` in your S3 bucket.
4. Watch both worker terminals for messages such as:

```text
received SQS message
loading document for s3://...
created N chunks
completed document_id=...
```

5. Refresh or wait for the web page to auto-refresh.
6. Open the document page after both processing runs complete.
7. Enter a query to compare the retrieved chunks from both strategies.

Useful AWS CLI checks:

```sh
aws s3 ls s3://$S3_BUCKET_NAME/uploads/
aws sqs get-queue-attributes --queue-url "$FIXED_SIZE_QUEUE_URL" --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible
aws sqs get-queue-attributes --queue-url "$PARAGRAPH_AWARE_QUEUE_URL" --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible
```

## Troubleshooting

- If uploads fail, check `S3_BUCKET_NAME`, AWS credentials or instance role
  permissions, and the S3 bucket policy.
- If workers wait forever, check the S3 notification, SNS topic, SNS-to-SQS
  subscriptions, SQS queue policies, and queue URLs.
- If the document appears but never becomes ready, check both worker terminals
  for errors and confirm each worker is connected to the correct queue.
- If database errors occur, check `DATABASE_URL`, database security group rules,
  username/password, and whether the database is reachable from the web and
  worker machines.
- If you want to clear the demo database rows, use the web app's reset button.
  This does not delete uploaded objects from S3.
