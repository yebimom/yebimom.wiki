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

### 주의할 점 ###
모든 개발은 반드시 `USERNAME/yebimom` ( `origin` )에서 이루어져야 한다. 즉, `upstream` 레포에서는 절대로 `git push`를 보내면 안된다. 최신 소스를 받아올 때, `git pull upstream develop`으로 소스만 받아오자.

```
$ git pull upstream develop
```

만약 소스를 업로드 하고 싶을 때는 2가지 과정을 거쳐야 한다. 

1. `git push origin develop`로 origin repo 에 소스를 올린다.
2. github에서 자체적으로 제공하는 Pull Request 기능을 이용한다.

### git flow 사용하기 ###

```
$ git flow init
```

```
(develop)$ git flow feature start SOME_FEATURE_TO_DEVELOP

Switched to a new branch 'feature/SOME_FEATURE_TO_DEVELOP'

Summary of actions:
- A new branch 'feature/SOME_FEATURE_TO_DEVELOP' was created, based on 'develop'
- You are now on branch 'feature/SOME_FEATURE_TO_DEVELOP'

Now, start committing on your feature. When done, use:

     git flow feature finish SOME_FEATURE_TO_DEVELOP

(feature/SOME_FEATURE_TO_DEVELOP)$ ...
```

```
(feature/SOME_FEATURE_TO_DEVELOP)$ git flow feature finish SOME_FEATURE_TO_DEVELOP
```
![http://nvie.com/img/git-model@2x.png](http://nvie.com/img/git-model@2x.png)
