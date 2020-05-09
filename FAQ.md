
## Is PLMCompanion server addon required?

The core functionality is managed by the server-side addon. Why? Because it is impossible to execute commands platform-agnostic without an external tool which runs on another machine. During implementation, there was a suggestion that we should support the only Linux to be able to connect via SSH or to execute commands directly from IDE on the localhost. But we figured out that external tools will be the best solution.

***
