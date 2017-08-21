## Charging Steps

### Step 1: Getting token
To use any api follow below steps
1. call getToken with client_id and client_secret (to be provided by us)
2. in response you will get accessToken
3. use access token to make any other API call

### Step 2: Push OTP
Use pushOTP to send one time password to customer . Customer will get the OTP over SMS. In addition in the response of the API the application will get otpTrasactionId.

### Step 3: Charge with OTP
Use ChargeWithOTP to send the otpTrasactionId and the OTP to finally charge the customer. Customer will get an SMS.