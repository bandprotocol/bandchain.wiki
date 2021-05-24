# Setting Up Yoda with Google Cloud Function Executor

## Creating Google Cloud Function

In your Google cloud platform account, go to [Cloud Functions Page](https://console.cloud.google.com/functions) and click **Create function**.

![](https://i.imgur.com/BaYqouG.png)

### Configuration part

Follow the following steps:
* Choose your **Function name** and **Region**
* Set **Trigger type** to HTTP
* For **Authenication**, choose Allow unauthenicated invocations

![](https://i.imgur.com/FOlt2gw.png)

Scroll further to **VARIABLES, NETWORKING, AND ADVANCED SETTINGS** in **ADVANCED** section. We recommend using 1 GiB RAM and 12 seconds timeout.

![](https://i.imgur.com/CT3HR1z.png)


for **ENVIRONMENT VARIABLES** section, add 2 Runtime environment variables: `MAX_EXECUTABLE` to 8192 (8 MB) and `MAX_DATA_SIZE` to 256.

![](https://i.imgur.com/hILIEcJ.png)

Click **next** go to the code setting.

### Code part

Follow the following steps:
* Choose **Runtime** to `Python 3.7.`
* Set **Entry point** to `execute`
* Choose **Source code** to `ZIP Upload`
* You need to upload [the runtime zip](https://github.com/bandprotocol/data-source-runtime/releases/download/v2.0.0/google-cloud-function.zip).
* For **Stage bucket**, if you don't have an existing stage bucket, create a new one.
* Then click **Deploy**

![](https://i.imgur.com/4Xc0COh.png)

***


If the deployment is successful, You will see the correct symbol.

![](https://i.imgur.com/iGdsIio.png)

## Test your function

Let's get `Trigger URL` by clicking the function name and go to `Trigger` tab. 

![](https://i.imgur.com/d0hIYtu.png)


You can test the endpoint using `curl`

```
curl --location --request POST '<your_trigger_url>' \
--header 'Content-Type: application/json' \
--data-raw '{
    "executable": "IyEvdXNyL2Jpbi9lbnYgcHl0aG9uMwoKaW1wb3J0IHN5cwoKZGVmIG1haW4oZGF0YSk6CiAgICByZXR1cm4gZGF0YQoKCmlmIF9fbmFtZV9fID09ICJfX21haW5fXyI6CiAgICB0cnk6CiAgICAgICAgcHJpbnQobWFpbigqc3lzLmFyZ3ZbMTpdKSkKICAgIGV4Y2VwdCBFeGNlcHRpb24gYXMgZToKICAgICAgICBwcmludChzdHIoZSksIGZpbGU9c3lzLnN0ZGVycikKICAgICAgICBzeXMuZXhpdCgxKQo=",
    "calldata": "\"Hello lambda\"",
    "timeout": 3000
}'
```
The expected result should be:
```
{
    "returncode": 0,
    "stdout": "Hello lambda\n",
    "stderr": "",
    "error": "",
    "version": "google-cloud-function:1.1.2"
}
```

