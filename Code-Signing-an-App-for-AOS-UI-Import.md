Once an application is compiled and ready for deployment via AOS UI, use
the following process to create and sign a package that can then be
uploaded.  

If the application is a oneM2M AE and has not yet been registered in
AOS, first obtain the credential ID, otherwise skip to Code Signing Tokens.

### **AE Registration Credentials (Optional)**

In AOS UI:

-   Select **More** → **System Settings**

-   Click the **AE Registration Credentials** tab

-   Enter the Application Identified (App-ID) of the application to be
    deployed, then click the **Generate Credential ID** button

<img src="attachments/1840971782/1870233618.png?width=760"
class="image-center" loading="lazy"
data-image-src="attachments/1840971782/1870233618.png" data-height="420"
data-width="1472" data-unresolved-comment-count="0"
data-linked-resource-id="1870233618" data-linked-resource-version="2"
data-linked-resource-type="attachment"
data-linked-resource-default-alias="1.png"
data-base-url="https://aetheros.atlassian.net/wiki"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="1840971782"
data-linked-resource-container-version="1"
data-media-id="14236684-54f3-4995-9068-fc034b9078c6"
data-media-type="file" width="760" alt="1.png" />

-   Copy the **Application Credential ID** and paste it into a file
    named “**credential-id**” in the same directory as the application
    binary

<img src="attachments/1840971782/1870168067.png?width=760"
class="image-center" loading="lazy"
data-image-src="attachments/1840971782/1870168067.png" data-height="366"
data-width="1444" data-unresolved-comment-count="0"
data-linked-resource-id="1870168067" data-linked-resource-version="1"
data-linked-resource-type="attachment"
data-linked-resource-default-alias="2.png"
data-base-url="https://aetheros.atlassian.net/wiki"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="1840971782"
data-linked-resource-container-version="1"
data-media-id="1c158806-2626-4849-87cd-8d23f1e34b9f"
data-media-type="file" width="760" alt="2.png" />

### **Code Signing Tokens**

In AOS UI:

-   Select **More** → **System Settings**

-   Click the **Code Signing Tokens** tab

-   Enter the Application Identified (App-ID) of the application to be
    deployed, then click the **Generated Token** button

<img src="attachments/1840971782/1870135300.png?width=760"
class="image-center" loading="lazy"
data-image-src="attachments/1840971782/1870135300.png" data-height="378"
data-width="1444" data-unresolved-comment-count="0"
data-linked-resource-id="1870135300" data-linked-resource-version="1"
data-linked-resource-type="attachment"
data-linked-resource-default-alias="3.png"
data-base-url="https://aetheros.atlassian.net/wiki"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="1840971782"
data-linked-resource-container-version="1"
data-media-id="17537b1e-c185-46e4-98b2-af92605c266c"
data-media-type="file" width="760" alt="3.png" />

-   Copy the **Code Signing Token** for use in the next steps below

<img src="attachments/1840971782/1869938697.png?width=760"
class="image-center" loading="lazy"
data-image-src="attachments/1840971782/1869938697.png" data-height="318"
data-width="1445" data-unresolved-comment-count="0"
data-linked-resource-id="1869938697" data-linked-resource-version="1"
data-linked-resource-type="attachment"
data-linked-resource-default-alias="4.png"
data-base-url="https://aetheros.atlassian.net/wiki"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="1840971782"
data-linked-resource-container-version="1"
data-media-id="d61f0ae0-6a37-46fa-8d53-ab4daff163cd"
data-media-type="file" width="760" alt="4.png" />

### Certificate Signing Request

In a terminal at the same directory as the app binary and manifest.json:

Make sure the SDK environment is sourced (.
AOSSDKPATH/environment-setup-*)
or run the SDK subshell (AOSSDKPATH/aossdkshell)

The default RA is https://policynet-ra.m2m.aos:18090.  If this is not the correct RA url for your environment, use the --URL option to specify it.

If the hostname of the RA does not resolve to an IP address, you'll either need to use the --URL option and replace the hostname with its IP address in the url, or add an entry in your /etc/hosts file.

-   Run the following command in the terminal, the app-id is not
    required if running within the same directory as the manifest.json

    ``` java
    aoscsr [--app-id APP_ID] [--url URL] token
    example: aoscsr VVV123SSSS444BBBQ 
    ```

-   Upon success, you should see the following:

    ``` java
    Sending Certificate Signing Request
    ...Success
    Sending Certificate Confirmation
    ...Success

    Updated certs and key saved to:  certs
    ```

### Packaging and Signing the App

In a terminal at the same directory as the app binary and manifest.json:

Make sure the SDK environment is sourced (.
AOSSDKPATH/environment-setup-*)
or run the SDK subshell (AOSSDKPATH/aossdkshell)

-   Run the following command in the terminal to create an aos package

    ``` java
    aospkg
    ```

-   Upon success, you should see the following:

    ``` java
    Created aos_sample_app-1.0.aos
    ```

-   Sign the package using the certs obtained from the CSR above by
    running the following command

    ``` java
    aossignpkg
    ```

-   Upon success, you should see the following:

    ``` java
    Updated aos_sample_app-1.0.aos
    ```
