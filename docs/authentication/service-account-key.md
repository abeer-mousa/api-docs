# App Account ID

The Service Account Key is a secure token that provides privileged access to your Coretava account APIs.

#### Steps to Generate a Service Account Key

1. **Log in** to the Coretava admin dashboard using your admin credentials

   <Image border={false} src="https://files.readme.io/9bc5fe7d72e44994767107f5ae54832cd1b127eed9d94e86dc7a644450abd49f-image.png" />

2. **Click** on your user account icon in the top-right corner of the dashboard

   <Image border={false} src="https://files.readme.io/8a38c76b0211f2ceabd40ed997e1213472ef834ceebb89c223d279d38d216756-image.png" />

3. **Select** "API Settings" from the dropdown menu

   <Image border={false} src="https://files.readme.io/bc20bfc84c2ae73e7fd7c07e809bc3072a9164cf4755f32f858b019e6e5e3495-image.png" />

4. **Click** "Generate a New Key" on the API Settings page

   <Image border={false} src="https://files.readme.io/0e262284371ca261fe7adda8b12dec4cb44aa008ed294aba2befddeb79d005f1-image.png" />

5. **Copy** the generated Admin Token and store it securely

   <Image border={false} src="https://files.readme.io/50ac163f9ebfdcf8a985f84f20879de271cdb9dcca7c59da32ecfd699eb61457-image.png" />

#### Using the Service Account Key

Include the Service Account Key in your API requests using the `x-coretava-access-token` header:

```http
x-coretava-access-token: YOUR_SERVICE_ACCOUNT_KEY
```

<Callout icon="🛑" theme="error">
  **Security Warning**: The Service Account Key grants privileged access to your Coretava account. Keep it secure and never share it publicly, commit it to version control, or expose it in client-side code.
</Callout>
