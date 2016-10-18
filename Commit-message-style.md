Commit messages should contain a short summary followed by a blank line then a thorough description.
Any issues fixed by the commit should be referenced by their GitHub issue number.

### Example

```
ciao-launcher: Don't send payload for ssntp.FULL/OFFLINE status messages

These status messages are defined to have a zero length payload
associated with them. Let's avoid the overhead of creating the payload
when sending ssntp messages of these types.

Additionally this change makes sendStatusCommand report an error
message if an unsupported status type is used.

Fixes: #11
Signed-off-by: Rob Bradford <robert.bradford@intel.com>
```