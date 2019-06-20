[Loader for Castanets]
1. Incomplete loading in the default path
2. loader service를 사용하는 architecture
3. Hybrid loader architecture
 - file:// 처리 (webapp 시나리오)
 - cookie, cache 등 처리

[Shared memory 관련 구현]
1. Incomplete loading in the default path
2. gpu compositing
 - command buffer
 - gpu(texture) buffer
 - shared state
3. font
4. discardable shared memory
5. audio
6. video
7. visited links
 
[workaround 제거]
- fake process 7777 코드 제거
- histogram
- visited links (shared memory)
- ruleset file

[안정화 작업]
- debug 빌드 및 실행
- unit test 돌리기
- unit test 코드 추가(?)