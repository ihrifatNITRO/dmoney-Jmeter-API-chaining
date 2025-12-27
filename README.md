# Dmoney API Chaining using JMeter

## Summary
This project demonstrates performance testing and API chaining on the Dmoney transaction API. The main objective was to simulate real-world financial transactions by chaining authentication (Admin Login) with multiple subsequent transaction threads (Deposit, Send Money, Payment) using Apache JMeter.
The test plan utilizes a "setUp Thread Group" to handle one-time authentication and uses "JSR223 PostProcessors" to pass the global authorization token to other thread groups.

## Test Scenarios
### 1. Admin Login (Setup)
- **Description:** Logged in as Admin once to generate an authentication token.
- **Action:** Stored the token globally for use in all other thread groups.

### 2. Agent Deposit
- **Description:** Simulated 5 Agents depositing money into 10 distinct Customer accounts.
- **Data Source:** _deposit.csv_

### 3. Send Money
- **Description:** Simulated 5 Customers sending money to 10 other Customers.
- **Data Source:** _sendMoney.csv_

### 4. Merchant Payment
- **Description:** Simulated 5 Customers making payments to 2 Merchants.
- **Data Source:** _payment.csv_

## Technology Used
- **Tool:** Apache JMeter
- **JDK:** JDK 21 LTS

## Prerequisites
- Idea about API
- Postman

## JMX Report
<img width="1527" height="866" alt="image" src="https://github.com/user-attachments/assets/f6675eec-8e2e-4d9f-b1d3-5343ad4ed0fe" />
<img width="1517" height="621" alt="image" src="https://github.com/user-attachments/assets/80ef84be-06e8-4c9b-9e7f-c00a29f1b094" />
<img width="1506" height="498" alt="image" src="https://github.com/user-attachments/assets/e659b43e-8567-409b-915b-bbc83fc02770" />


