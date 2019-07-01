
### Enable GPU features on Castanets. [epic]
- Enable GPU compositing for castanets_69 branch. [task]
  - Share command buffer & one-copy texture from renderer to GPU process. [subtask]
  
- WebGL and 2D Canvas support on Castanets [task]
  - Share get buffer from GPU to renderer process. [subtask]
  - Handle shared state. [subtask]

### [Feature] Resource Loader Architecture Design and Optimization for Distributed Web Engine [epic]
- Network service to run on renderer device. [task]
  - The connection between utility(network service) and renderer process using Unix domain sockets. [subtask]
  - Automatic launch of network service process on renderer device. [subtask]
  - Handle file protocol in renderer-side loading. [subtask]
  - Check cookie and cache policy in renderer-side loading. [subtask]

### Handle Shared memory [epic]
  - font
  - discardable shared memory
  - audio
  - video
  - Visited links
  - Ruleset
  - Histogram

### Run on Android [epic]
- Fix build breaks on Android [task]

### Refactor? [epic]
- Remove workaround [task]
  - Fake process 7777 [subtask]

### Stability [epic]
- Turn on DCHECK [task]
- Run unit-tests [task]

### Infra(Github) [epic]
- Build bots
- ETC