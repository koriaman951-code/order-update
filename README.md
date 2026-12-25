# order-update
An event-driven order-notification automation built in self-hosted n8n. Incoming POST requests to /new-order are normalized into structured order fields, sent as a real-time Telegram alert to the store owner (@cus_update_bot), and emailed to the customer via Gmail. Failed executions are routed out of the main flow into a dedicated error handler workflow using an Error Trigger and Gmail alert node.

Key Features (bulleted for README)
Webhook Ingestion: Listens for POST payloads at /new-order

Data Mapping: Extracts order_id, customer_email, product_name, and total

Owner Alert: Pushes formatted order notifications to Telegram

Customer Confirmation: Sends dynamic order confirmation emails via Gmail

Isolated Error Logging: Uses a separate error handler workflow linked in workflow settings to email failure metadata (workflow.name, lastNodeExecuted, error.message, and execution URL) without self-looping
