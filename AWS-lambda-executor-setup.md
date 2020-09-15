# Setting Up Yoda with Lambda Executor 

Yoda uses an external executor to resolve requests to data sources. Currently, it supports AWS Lambda (through REST interface). In future releases, yoda will support more executors and allow you to specify multiple executors to add redundancy.

## Creating Lambda Function

In your AWS account, go to [AWS Lambda Page](https://ap-southeast-1.console.aws.amazon.com/lambda/home?region=ap-southeast-1#/functions) and click **Create function**.

![](https://i.imgur.com/Y9GMJ3l.png)

Follow the following steps:
- Select **Author from Scratch**
- Choose your **Function name** It will be your endpoint route.
- Set **Runtime** to `Python 3.7`
- For **permission**, if you don't have an existing role, create a new one.

![](https://i.imgur.com/3ROjKCL.png)

Click **Create function**. Once everything is complete, You will see this page.

![](https://i.imgur.com/wFBGAVn.png)

Scroll down to Function code panel and click Actions -> Upload a `.zip` file. You will need to upload (the runtime zip)[https://github.com/bandprotocol/bandchain/releases/download/v1.2.4/lambda-yoda.zip] .

![](https://i.imgur.com/ZKPqUZN.png)

![](https://i.imgur.com/ehVJeVV.png)

Scroll down to **Environment variables** section and add 2 environment variables: `MAX_EXECUTABLE` to 8192 (8 MB) and `MAX_DATA_SIZE` to 256.

![](https://i.imgur.com/JF3QH3O.png)

Scroll further to **Basic Settings** and update the runtime configurations. We recommend using 512MB RAM and 12 seconds timeout.

![](https://i.imgur.com/n8nfIL9.png)

We will use **API Gateway** for receiving a request from our Yoda program. Let’s create a new trigger by clicking **+ Add trigger** -> **API Gateway** and follow the setup wizard to create a new API endpoint connecting to your Lambda function.

![](https://i.imgur.com/nkMsAiv.png)

![](https://i.imgur.com/mwX0NVL.png)

![](https://i.imgur.com/WJxG9Es.png)

Once completed, you will see the **API endpoint** that will be used as the endpoint URL to test your Lambda function. 

You can now test the endpoint using `curl`

```shell
curl --location --request POST '<your_api_endpoint>' \
--header 'Content-Type: application/json' \
--data-raw '{
    "executable": "IyEvdXNyL2Jpbi9lbnYgcHl0aG9uMwoKaW1wb3J0IHN5cwoKZGVmIG1haW4oZGF0YSk6CiAgICByZXR1cm4gZGF0YQoKCmlmIF9fbmFtZV9fID09ICJfX21haW5fXyI6CiAgICB0cnk6CiAgICAgICAgcHJpbnQobWFpbigqc3lzLmFyZ3ZbMTpdKSkKICAgIGV4Y2VwdCBFeGNlcHRpb24gYXMgZToKICAgICAgICBwcmludChzdHIoZSksIGZpbGU9c3lzLnN0ZGVycikKICAgICAgICBzeXMuZXhpdCgxKQo=",
    "calldata": "\"Hello lambda\"",
    "timeout": 3000
}'
```

The expected result should be:
```json
{
    "returncode": 0,
    "stdout": "Hello lambda\n",
    "stderr": "",
    "error": "",
    "version": "lambda:1.2.4"
}
```

If all goes well, you can configure the endpoint as `yoda`’s executor.

```shell
yoda config executor "rest:<your_aws_lambda_endpoint>?timeout=7s"
```
