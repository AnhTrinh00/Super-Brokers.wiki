## Identify sensitive information stored by your software and explain how you plan to protect it.
### Sensitive Information:
User passwords: Stored as hashed (using bcrypt) values.

Trade histories and portfolio details: Stored in MongoDB, accessible only through authenticated requests.

Stock recommendations: Although not sensitive information, the AI model used must ensure user privacy by only processing necessary inputs.

### Protection Plan:
Encryption: Sensitive data (such as passwords) will be encrypted both in transit (using HTTPS) and at rest (in MongoDB).
Access Control: Only authorized users can access certain functionalities (e.g., trade history, portfolio).

## Identify possible attack vectors and explain your protection plan.
### Potential Attack Vectors:
SQL Injection/NoSQL Injection: The app is vulnerable to injection attacks if user inputs aren't properly sanitized. MongoDB queries will be sanitized, and parameterized queries will be used to prevent injection attacks.

Broken Authentication: Weak or predictable passwords could allow attackers to compromise user accounts. To address this, password strength validation will be implemented.

Insecure Data Storage: The app stores user portfolios and trade data in MongoDB. To protect this information, access control policies will ensure that only authenticated users can access specific data.

### Protection Plan:
Encryption: HTTPS will be used for all data transmitted between the client and server.
Regular Security Audits: Code reviews, penetration testing, and dependency checks will be part of the development cycle to uncover vulnerabilities early.
