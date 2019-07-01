
### Enable GPU features on Castanets. [epic]
- Enable GPU compositing for castanets_69 branch. [task]
  - Share command buffer & one-copy texture from renderer to GPU process. [subtask]
  
- WebGL and 2D Canvas support on Castanets [task]
  - Share get buffer from GPU to renderer process. [subtask]
  - Handle shared state. [subtask]

### [Feature] Resource Loader Architecture Design and Optimization for Distributed Web Engine [epic]
- Network service to run on renderer device: _How should media player be handled in this case? Network service on both side?_ [task]
  - The connection between utility(network service) and renderer process using Unix domain sockets. [subtask]
  - Handle file protocol in renderer-side loading. [subtask]
  - Check cookie and cache policy in renderer-side loading. [subtask]
- Automatic launch of network service process on renderer device. [task]

### Shared Memory Sync in Multiple Connections Scenario [epic]

### MM on Castanets. [epic]

### Handle Shared memory [epic]
- Handle shared memory for font.
- Handle shared memory for discardable shared memory.
- Handle shared memory for audio.
- Handle shared memory for visited links.
- Handle shared memory for ruleset.
- Handle shared memory for histogram.

### Service Discovery Manager [epic]
- Migrate SDM from 63 and check if it is working properly with 69. [Task]

### Run on Android [epic]
- Fix build breaks on Android. [task]

### Refactor [epic]
- Remove workaround [task]
  - Remove workaround for fake process 7777 : _Let's be more specific_ [subtask]

### Stability [epic]
- Turn on DCHECK. [task]
- Run unit-tests. [task]

### Infra(Github) [epic]
- Build bots.
  - Daily binary for Android
  - Daily binary for PC
  - Daily binary for Tizen
  - Build test for Pull Request
- ETC