예비맘은 버전 관리를 위해서 `git`을 사용한다. 이 git 을 사용하는 방법론이 여러가지가 있는데 그 중에서 [git-flow](http://nvie.com/posts/a-successful-git-branching-model/)를 사용하는 방법에 대해서 알아보고 사용토록 하자.


### github 설정하기 ###

일단 시작하기에 앞서 알아두어야할 점은 2 개의 다른 remote repository를 사용한다는 점이다. 하나는 `USERNAME/yebimom`, 그리고 나머지 하나는 `yebimom/yebimom`이다. 이 두개를 각각 `origin`, `upstream`이라고 부른다. `yebimom/yebimom` 저장소를 fork 한 이후에 아래의 명령어로 remote repo를 설정하자.

```
$ git clone git@github.com:USERNAME/yebimom.git
```

```
$ git remote add upstream git@github.com:yebimom/yebimom.git
```

이제 `git remote` 명령어로 로컬에서 확인을 해보면 local git repo가 두 개의 remote repo를 가리키고 있음을 확인할 수 있다.

```
$ git remote 
origin <- USERNAME/yebimom을 가리킨다.
upstream <- yebimom/yebimom을 가리킨다.
```

### git flow 사용하기 ###
![http://nvie.com/img/git-model@2x.png](http://nvie.com/img/git-model@2x.png)
