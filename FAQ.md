
## Is PLMCompanion server addon required?

Core functionality is managed by server side addon. Why? Because it is imposible to execute commands platform agnostic whithout external tool which runs on other machine. During implementation there was a suggestion that we should support only linux to be able to connect via SSH, or to execute commands directly from IDE on localhost. But we figured out that external tool will be best solution.

***
