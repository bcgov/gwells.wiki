GWELLS has, and will continue to, accept related documentation with well construction, alteration, decommission reports.  They are PDF's, JPG's, etc and are currently stored on the Z:\\ LANShare:
* \\\level\s400005\WPS\

The filenames are currently of the form "WTN 69913_Well Construction.pdf" or "WTN 69953_Well Alteration.pdf" (i.e. WTN 'space' Well-Tag-Number 'underscore' type-of-document.file-type), and organized within subfolders:
* 010000
* 020000
* 030000
* ...

There are approximately (<enter thousands of documents) historical documents and although there is no public access to them, there has historically been 15,000 webpage views of "Report 1"-type reports. 

In the GWELLS world, we envision buckets of documents, one for public-releasable and the other for not-yet-public-releaseable.  Once staff had approved a document for release, that document would be moved to the other bucket.

![](https://gist.githubusercontent.com/garywong-bc/50b626be7ac3cd0b55ed2ca0ced9dedd/raw/fca98bed0d701816cf21493adc2e62fd6cd87145/related-documents.jpg)

![](https://user-images.githubusercontent.com/32139014/34541790-7fc2ec0e-f08e-11e7-917b-58261c35806f.jpg)

See [Conceptual Requirements](https://spc-env.gov.bc.ca/WISP/GWELLS%20Project%20Documents/03_Analysis/Document%20Management%20Requirements/Conceptual%20Requirements.docx) for more details.

OpenShift Opaque Secrets are used to specify settings:
* S3_HOST=s3.ca-central-1.amazonaws.com
* S3_ROOT_BUCKET=gwells-docs
* MINIO_ACCESS_KEY=<>
* MINIO_SECRET_KEY=<>

By definition the S3_* secrets are for the publicly viewable documents.  The MINIO_* secrets are for accessing the internal Minio S3 server (deployed on the gwells-minio pod).  Since the [Minio SDK](https://docs.minio.io/docs/python-client-quickstart-guide) to access both S3 servers (public and private), there will need be another pair of keys:
* S3_ACCESS_KEY=<>
* S3_SECRET_KEY=<>


NOTE: CSNR InfoSec has asked about security, and some it is addressed on the Amazon AWS FAQ [page](https://aws.amazon.com/s3/faqs/#security). The GWELLS S3 Bucket will have an additional security policy enabled (see  [Denies Access to AWS Based on the Source IP](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_aws_deny-ip.html).
```
{
  "Version": "2012-10-17",
  "Statement": {
    "Effect": "Deny",
    "Action": "*",
    "Resource": "*",
    "Condition": {"NotIpAddress": {"aws:SourceIp": [
      "192.0.2.0/24",
      "203.0.113.0/24"
    ]}}
  }
}
```

