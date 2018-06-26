The default read timeout for the client is 60 seconds and the default connect timeout is 15 seconds.  In some cases, you may need to increase that (for example, if you are issuing a large multi-delete call or a call that may take longer than 60 seconds).  To change the timeouts, set the following properties on the `S3Config` instance passed to the client constructor:
```
S3Config s3Config = ...
// set connect timeout:
s3config.setProperty(ClientConfig.PROPERTY_CONNECT_TIMEOUT, 30000); // value is MS
// set read timeout (for long-running calls):
s3config.setProperty(ClientConfig.PROPERTY_CONNECT_TIMEOUT, 300000); // value is MS

S3Client s3Client = new S3JerseyClient(s3Config);
```
