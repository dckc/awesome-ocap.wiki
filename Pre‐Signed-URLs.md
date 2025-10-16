**Intent:** Delegate temporary, narrow authority to access a specific resource via a signed URL.  

**Context:**  
A service needs to let an untrusted client read or upload an object (e.g. a file) without sharing full credentials or maintaining a session.  

**Solution:**  
Issue a URL containing the object’s identity, an expiry time, and a cryptographic signature.  
Possession of the URL grants exactly the authorized operation (GET, PUT, etc.) until it expires.  
The URL *is* the capability.  

**Consequences:**  
✔️ Least authority by construction  
✔️ Stateless and scalable  
⚠️ Bearer semantics — must protect against link leakage  

**Related patterns:** [[Bearer Token]], [[Magic Link]], [[CareTaker]]

**Citations:**  
- [*Download and upload objects with presigned URLs*](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) — AWS S3 User Guide (original concept, 2013; updated 2024).  
- [*Securing Amazon S3 presigned URLs for serverless applications*](https://aws.amazon.com/blogs/compute/securing-amazon-s3-presigned-urls-for-serverless-applications/) — AWS Compute Blog (2025-05).  
- [*Create and Use SAS Tokens*](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview) — Microsoft Azure Docs (2016).  
- [*Signed URLs*](https://cloud.google.com/storage/docs/access-control/signed-urls) — Google Cloud Storage Docs (2017).  
