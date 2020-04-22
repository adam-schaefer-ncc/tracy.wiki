## Example Generic Workflow

The simplest workflow requires the following elements:

* Tracy installed and running using the [documentation](https://github.com/nccgroup/tracy/wiki/Getting-Started)

With the browser set up with the tracy extension, map out the application as you normally would. This involves clicking buttons, signing up for accounts, and editing form fields. Basically, gather as much information about the features of the application as possible. While mapping the application, use `tracy` payloads to mark particular input fields as potential sources of taint. After the application is mapped, open the `tracy` UI by clicking the extension logo and view the data that was collected. Identify any known vulnerable cases of XSS that `tracy` calls out and verify and suspicious cases.

### Types of Tracy Payloads
* `zzXSSzz` - When `tracy` sees this string, it will be automatically replaced with a unique XSS polyglot before the final HTTP Request is submitted. This can be used to bypass client side validate without having to intercept and modify the request with a proxy. This string can be modified to fit various format restrictions (e.g. zzXSSzz@test.com, http://zzXSSzz.com, zzXSSzz.png). The resulting string will be identical to a `GEN-XSS` payload. 
* `GEN-XSS` - Directly inserts a unique XSS polyglot. Example: `\"'<rltizfdonk>`
* `GEN-PLAIN` - Directly inserts a unique string. Example: `varqapgxdd`
* `zzPLAINzz` - Directly inserts a unique string that can be modified similar to `zzXSSzz`.

For example, when signing up for an account use the `\"'<nwuifgipzp>` payload as the first and last name. If you notice there is no input validation on the client side, try the `\"'<ewvwcimcdt>` field to generate a payload.

## Examples using Google Gruyère

The first step

 