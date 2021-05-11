### in an empty prompt

1. ctrl-C : 새 프롬프트 나옴 (exit 1)
2. ctrl-D : exit 출력 후 쉘 종료됨
3. ctrl-\ : 아무것도 실행되지 않음

<br>

### in a prompt after you wrote some stuff

1. ctrl-C : 입력되던 것까지만 출력되고(개행), 새 프롬프트 나옴 (history 조회되지 않음) (exit 1)
2. ctrl-D : 아무것도 실행되지 않음
3. ctrl-\ : 아무것도 실행되지 않음

<br>

### after running a blocking command like cat or grep without arguments

1. ctrl-C : 입력을 기다리던 줄에서 `^C` 출력되고(개행) 새 프롬프트 나옴 (exit 130)
2. ctrl-D : 입력을 기다리던 줄이 사라지고 바로 새 프롬프트 나옴 (exit 0)
3. ctrl-\ : 입력을 기다리던 줄에서 `^\Quit: 3` 출력되고(개행) 새 프롬프트 나옴 (exit 131)

---

#### Repeat multiple times with different commands