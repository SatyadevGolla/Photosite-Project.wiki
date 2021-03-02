# AWS S3 Bucket creation.

> In AWS Management console, Click S3
> Click on "Create bucket" and give the bucket, a Unique name.
> Un-check the "Block all public access" and click on create bucket.

![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/S3/Created%20Bucket.png)

> To upload images, Click on "Upload"->"Add files", Select images from system to upload.

![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/S3/Files%20Uploaded.png)

### List of Images:

![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/S3/S3%20Bucket%20Images.png)

### Change of access of images to Public:

Go to each object and under object actions click on "Make public"

![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/S3/Successfully%20Edited%20Bucket%20Policy.png)

> Go to Bucket Permissions, Click on 'Edit' for Bucket policy.
> Click on 'Policy Generator', then choose "S3 Bucket Policy"
> Give * for principal.
> For Actions, select the boxes 'getobject' and 'putobject'
> Give Bucket ARN, at the end, append /* , then click on "Add Statement" and finally, "Generate Policy"
> Copy JSON - policy that has been generated and paste it in Bucket Policy window and save.

![](https://github.com/SatyadevGolla/Photosite-Project/blob/main/Wiki_Images/S3/Successfully%20Edited%20Bucket%20Policy.png)