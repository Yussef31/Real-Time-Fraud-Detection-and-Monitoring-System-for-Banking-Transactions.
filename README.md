# Real-Time-Fraud-Detection-and-Monitoring-System-for-Banking-Transactions.

┌─────────────────────┐
│   Data Sources      │
├─────────────────────┤
│ • Kaggle (History)  │
│ • CSV Generator     │
│ • Kafka Producer    │
│ • PostgreSQL        │
└──────┬──────────────┘
       ↓
┌─────────────────────┐
│  Kafka Topics       │
├─────────────────────┤
│ transactions        │
│ flagged_txns        │
└──────┬──────────────┘
       ↓
┌─────────────────────┐
│  MinIO (Raw Lake)   │
├─────────────────────┤
│ raw-transactions/   │
└──────┬──────────────┘
       ↓
┌─────────────────────┐
│  Snowflake          │
├─────────────────────┤
│ RAW → TRANSFORMED   │
│ → MARTS             │
└──────┬──────────────┘
       ↓
┌─────────────────────┐
│  PostgreSQL + PBI   │
├─────────────────────┤
│ Alerts & Reports    │
└─────────────────────┘
