# SNS + SQS
- SNS: pub/sub fanout
- SQS: queue, decouples producers
- Pattern: SNS topic → multiple SQS queues
- Add DLQ for failed messages
