### export -> envy key(env_name)로 가능한 것 (우리가 구현한 것)
* abc
* ab$c
* ab$c$d
* _efg
* ef_g
* efg_

(그 외의 경우는 export 자체의 기능보다는 파싱에 더 많은 시간과 노력을 쏟게 되어 처리하지 않음)
(ab*c 이런 경우는 아예 들어오지 않는다고 가정해서 실제 bash와 다른 결과가 나옴)

##### 구현하지 않았지만 실제 bash에서 가능한 것
* a"a"
* a""
* a"b$c"
* a''
* a9
* a'9'
* a"9"
* (a+=d)