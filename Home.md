`🎯 Purpose
Tests connectivity and authentication to iManage Work API before building the full service.
🔧 Key Features
1. Configuration Management:

Creates a simple imanage_config.ini file
Validates configuration before attempting connection
Clear error messages for missing/invalid settings

2. Connection Testing:

OAuth2 authentication with iManage
SSL/TLS configuration options
Network timeout handling
Simple API test to verify token works

3. User-Friendly Output:

Clear status messages with emojis
Detailed error reporting
Step-by-step progress indication

📋 How to Use
1. Install Dependencies:
bashpip install aiohttp configparser
2. Run the Script:
bashpython imanage_connection_test.py
3. First Run:

Creates imanage_config.ini template
Update the file with your actual iManage settings

4. Subsequent Runs:

Tests connection and authentication
Verifies API access with a simple call

📝 Configuration File Example
The script creates an imanage_config.ini file that you need to fill out:
ini[iManage]
server = your-imanage-server.com
database = your_database_name
username = your_service_account
password = your_password
rest_client_id = your_rest_client_id
rest_client_secret = your_rest_secret

[Connection]
timeout = 30
verify_ssl = false
🎪 Sample Output
🚀 iManage Connection Checker
==================================================
📋 Current Configuration:
   server: demo.imanage.work
   database: DEMO
   username: serviceaccount
   timeout: 30
   verify_ssl: False

🔄 Starting iManage connection test...
⏰ 2025-06-08 14:30:15
🌐 Connecting to: demo.imanage.work
👤 Username: serviceaccount
⚠️  SSL certificate verification is DISABLED
🔐 Attempting authentication...
✅ Authentication successful!
🎫 Token type: Bearer
📝 Scope: admin
⏳ Expires in: 3600 seconds
🔑 Access token (first 20 chars): 
🧪 Testing API call...
✅ API test successful!
📚 Library name: Demo Library
🆔 Library ID: DEMO
==================================================
🎉 Connection test completed successfully!
This component gives you a solid foundation to test your iManage connectivity before building the more complex parts`



`
ini[iManage]
server = your-imanage-server.com
database = your_database_name
username = your_service_account
password = your_password
rest_client_id = your_rest_client_id
rest_client_secret = your_rest_secret

[Connection]
timeout = 30
verify_ssl = false
`