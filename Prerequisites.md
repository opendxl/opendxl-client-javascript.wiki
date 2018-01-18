To use the OpenDXL JavaScript Client the following prerequisites must be
satisfied:
    
* DXL brokers (3.0.1 or later) deployed with an ePO managed environment or an
  [OpenDXL broker](https://github.com/opendxl/opendxl-broker).
  
* Node.js 4.0 or higher installed.

  >  **Note:** With versions of Node.js older than 4.8.1, you may encounter an
  > error with the following text when your client attempts to connect to the
  > broker:

  ```sh
  Error: unable to get issuer certificate
  ```

  > No workaround for this issue on the older Node.js versions is known at this
  > time.

* An OpenSSL version used by Node.js that supports TLSv1.2 (Version 1.0.1 or
  greater).

  To check the version of OpenSSL used by Node.js, type the following statement:

  ```sh
  $ node -pe process.versions.openssl
  ```

  The output should appear similar to the following:

  ```sh
  1.0.2n
  ```

  The version must be 1.0.1 or greater. Unfortunately, even the latest
  versions of OSX (Mac) still have version 0.9.8 installed by default. If you
  wish to use the JavaScript SDK with OSX, one possible workaround is to use a
  third party package manager (such as [Homebrew](http://brew.sh/)) to install
  a compatible Node.js and OpenSSL version.
