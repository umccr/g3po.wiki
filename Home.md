Welcome to the g3po wiki!

---

## Yet Another Gen3 Data Upload Flow

> **"R2, I Have A Bad Feeling About This"** -- C3PO

![gen3_mapfile_generating](https://user-images.githubusercontent.com/4586509/94901209-9fc78700-04d9-11eb-9f93-c61c76e79e7a.png)

**Good day!**

> 💁‍♂️ Context: For the purpose of POC, you may be running Gen3 [compose-services](https://github.com/uc-cdis/compose-services) setup. You have configured Fence service for [data file upload to AWS S3 bucket](https://github.com/uc-cdis/compose-services#enabling-data-upload-to-s3) through [gen3-client](https://github.com/uc-cdis/cdis-data-client). This data upload process is also known as Creating a [Blank index record](https://github.com/uc-cdis/indexd#blank-record-creation-in-indexd) for data file upload, which then you [Map My Files](https://gen3.org/resources/user/submit-data/#3-map-uploaded-files-to-a-data-file-node) through WindMill data portal, for graph DD model. Typically this has done at the background through [ssjdispatcher](https://github.com/uc-cdis/ssjdispatcher) -- **S**QS **S**3 **J**ob **D**ispatcher service -- which launch [indexs3client](https://github.com/uc-cdis/indexs3client) update index task as Kubernetes batch job to update the Blank Index record created by [Fence data upload endpoint](https://petstore.swagger.io/?url=https://raw.githubusercontent.com/uc-cdis/fence/master/openapis/swagger.yaml#/data/uploadBlank), that called by `gen3-client upload` command flow. 

> The `ssjdispatcher` service is Kubernetes native setup, hence only avail in [Cloud Automation](https://github.com/uc-cdis/cloud-automation) setup route. So, we shall use `g3po` 🤖  to fill in the shortfall of the upload process flow.

- Required `Python >= 3.6`. Optionally you may wish to use Conda environment like so, then please activate it.
    ```
    conda create python=3.8 -n gen3
    conda activate gen3
    ```

- Install `g3po` as follows
    ```
    pip install g3po
    g3po version
    ``` 

- Prepare a workspace location for staging the upload tasks
    ```
    mkdir -p /tmp/gen3
    cd /tmp/gen3
    ```

- Copy over the downloaded `credentials.json` to staging workspace
    ```
    mv ~/Download/credentials.json /tmp/gen3
    ```

- Copy or prep your data file for upload to staging workspace

    ```
    touch victor_test1.txt
    echo "LOREM IPSUM" > victor_test1.txt
    ```

- Upload using `gen3-client` as follow:
    ```
    gen3-client upload --profile=gen3 --upload-path=vic_test1.txt
    2020/10/02 04:17:00 Finish parsing all file paths for "/tmp/gen3/submit-data/upload_flow/vic_test1.txt"
    
    The following file(s) has been found in path "/tmp/gen3/submit-data/upload_flow/vic_test1.txt" and will be uploaded:
        /gen3/submit-data/upload_flow/vic_test1.txt
    
    2020/10/02 04:17:00 Uploading data ...
    vic_test1.txt  35 B / 35 B [==============================================================================] 100.00% 0s
    2020/10/02 04:17:01 Successfully uploaded file "/tmp/gen3/submit-data/upload_flow/vic_test1.txt" to GUID f5f52160-d995-4c8b-8131-a149e5a12069.
    2020/10/02 04:17:01 Local succeeded log file updated
    
    
    Submission Results
    Finished with 0 retries | 1
    Finished with 1 retry   | 0
    Finished with 2 retries | 0
    Finished with 3 retries | 0
    Finished with 4 retries | 0
    Finished with 5 retries | 0
    Failed                  | 0
    TOTAL                   | 1
    ```

- Take note of GUID e.g. `... GUID f5f52160-d995-4c8b-8131-a149e5a12069` ☝️

- Check upload bucket using `head-object` query as follow:
    ```
    aws sso login --profile dev

    aws s3api head-object --profile dev --bucket g3po-gen3-dev --key f5f52160-d995-4c8b-8131-a149e5a12069/vic_test1.txt
    {
        "AcceptRanges": "bytes",
        "LastModified": "2020-10-01T18:17:01+00:00",
        "ContentLength": 35,
        "ETag": "\"64503f07db17f16d48cfb9d8e0553d7b\"",
        "ContentType": "binary/octet-stream",
        "ServerSideEncryption": "AES256",
        "Metadata": {}
    }
    ```

- Generate md5 checksum
    ```
    md5sum vic_test1.txt
    64503f07db17f16d48cfb9d8e0553d7b  vic_test1.txt
    ```

- Determine file size in bytes
    ```
    wc -c vic_test1.txt
          35 vic_test1.txt
    ```

- Query Gen3 _indexd_ service using GUID
    ```
    g3po index get f5f52160-d995-4c8b-8131-a149e5a12069 | jq
    {
      "acl": [],
      "authz": [],
      "baseid": "6f6f27fa-f81c-40b8-bb0e-751b9c425f52",
      "created_date": "2020-10-01T18:17:00.797405",
      "did": "f5f52160-d995-4c8b-8131-a149e5a12069",
      "file_name": "vic_test1.txt",
      "form": null,
      "hashes": {},
      "metadata": {},
      "rev": "88a8688b",
      "size": null,
      "updated_date": "2020-10-01T18:17:00.797411",
      "uploader": "user.name@g3po.org",
      "urls": [],
      "urls_metadata": {},
      "version": null
    }
    ```

- Please observe _https://[YOUR_GEN3_URL]/submission/files_ i.e. _Login > Submit Data > Map My Files_ where you should see uploaded file with status "generating..."

- Use `g3po` to update hash, size and urls to the blank record using ☝️ GUID
    ```
    g3po index blank update \
      --guid f5f52160-d995-4c8b-8131-a149e5a12069 \
      --rev 88a8688b \
      --hash_type md5 \
      --hash_value 64503f07db17f16d48cfb9d8e0553d7b \
      --size 35 \
      --urls s3://g3po-gen3-dev/f5f52160-d995-4c8b-8131-a149e5a12069/vic_test1.txt \
      --authz /programs/umccr/projects/vic \
      | jq
    
    {
      "baseid": "6f6f27fa-f81c-40b8-bb0e-751b9c425f52",
      "did": "f5f52160-d995-4c8b-8131-a149e5a12069",
      "rev": "a546bf88"
    }
    ```

- Please reload _https://[YOUR_GEN3_URL]/submission/files_ Now the uploaded file should change to Ready status. Select and continue with Map Files in WindMill data portal there.

> 🙋‍♂️  Please note that the Blank record update step using `g3po` or through Gen3 Python SDK can be automated, of course. Fork at [ohsu-comp-bio](https://github.com/ohsu-comp-bio/compose-services/blob/onprem/onprem/README.md) does this in polling approach. If AWS is not an issue, then another approach can be Push approach using S3 Event > trigger SQS queue > trigger Lambda function processing as Serverless approach -- which what we do at our [UMCCR data portal](https://github.com/umccr/data-portal-apis) backline data processing is about.

Please refer to [`g3po` README](https://github.com/umccr/g3po) for more ad-hoc CLI commands to work with Gen3 services, such as out-of-band data ingesting using manifest indexing and mapping to graph data dictionary model, and so on.

### Using SQL

> 🙋‍♀️   Wait! One more tip! Though using `g3po` or Gen3 Python SDK or some forms of update through application API call is recommended procedure, you can still update this blank record directly in the indexd database using ad-hoc query like so, since this is **for POC purpose**.

**WARNING: YOU SHOULD NOT DO THIS IN PRODUCTION** 

_Updating directly in application database through back-door is known to be resulted in broken system, in general. Unless you completely known what you are doing and side-effect consequences._ 🤪

```sql
select * from public.index_record where did='f5f52160-d995-4c8b-8131-a149e5a12069';
-- update file size in bytes
update public.index_record set size=35 where did='f5f52160-d995-4c8b-8131-a149e5a12069';

select * from public.index_record_authz;
-- update authz
insert into public.index_record_authz(did, resource) values('f5f52160-d995-4c8b-8131-a149e5a12069', '/programs/umccr/projects/vic');

select * from public.index_record_hash;
-- update file md5 hash
insert into public.index_record_hash(did, hash_type, hash_value) values('f5f52160-d995-4c8b-8131-a149e5a12069', 'md5', '64503f07db17f16d48cfb9d8e0553d7b');

select * from public.index_record_url;
select * from public.index_record_url_metadata;
-- update urls
insert into public.index_record_url(did, url) values('f5f52160-d995-4c8b-8131-a149e5a12069', 's3://g3po-gen3-dev/f5f52160-d995-4c8b-8131-a149e5a12069/vic_test1.txt');
```