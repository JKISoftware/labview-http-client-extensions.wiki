# Current Specific Limitations of the native LabVIEW HTTP Client
The following are a list of challenges with the native LabVIEW HTTP Client
* Can't create new Handles when a GET operation is in progress, which limits the ability to do parallel operations. The solution to this problem is to pre-allocate a "pool" of handles before doing the HTTP GET operation.
* There's no way to abort a GET that's in progress (however, doing a VI:Abort on the top-level VI in the call chain of the GET operation works to abort it)
* There's do direct way to monitor the progress of a GET operation (however, there's a hack in that one can specify an output file, instead of simply returning the string data of the body, and monitor the output file size on disk)

# Common Use Cases (not directly addressed by native LabVIEW HTTP Client)
The following are a set of common use cases that are not directly implemented in the native LabVIEW HTTP Client:
* **Asynchronous GET** with ability to (A) monitor progress and (B) abort the operation if needed
* **Follow redirects automatically** -- the developer must manually parse the response headers to see if a 3xx code was returned, then parse the redirect URL in the headers, and then try the operation again with the new URL.