It is also possible to ‘Hybrid Azure AD Join’ a system. This is when a system is both domain bound and azure ad joined to get the best of both scenarios. It also allows non windows 10 systems to be managed within ‘Azure Ad’ however it is more limited than the other windows 10 options. It does not impact or create any local profiles and JumpCloud can run alongside this scenario. In this scenario be advised that end user education may be required to ensure users follow a password reset workflow that updates both Azure AD and JumpCloud.

```diff
- Hybrid Azure AD Join is not supported with JumpCloud takeover.
```