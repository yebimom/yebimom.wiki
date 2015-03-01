`Github`에 관한 기능을 정리해보도록 하겠습니다. 사용법에 대한 기초적인 내용은 생략하고 좀 더 개념적인 내용이랑 약간은 생소할 수 있는 기능을 설명하겠습니다.

Git Workflow
===

우선 팀의 git workflow를 그려보겠습니다. 저희 팀은 현재 `시작 단위 5명의 소규모 비공개 개발 형태`입니다. 즉, 아래 이미지처럼 한 서버를 중심으로 각 개발자가 협업을 하는 형태입니다.   

간략히 설명을 드리면, 제일 먼저 서버의 브랜치로부터 코드를 받아 적용하는 과정인 `git fetch`, `git merge`가 필요합니다. `git fetch`는 remote branch로부터 사용자의 working directory에 코드를 받는 과정이고 `git merge`는 받은 코드를 사용자의 working directory에 적용하는(merge) 과정입니다.   

두개의 과정을 거칠 필요가 없다면 `git pull`명령을 사용하시길 권장합니다.  `git pull`은 이러한 `fetch & merge`과정을 한 번에 실행시켜주는 명령입니다.
![git private work flow](http://git-scm.com/book/en/v2/book/05-distributed-git/images/small-team-flow.png)
위에 그림을 쉘 코드로 풀어서 적어보겠습니다. 

상황은 먼저, `1. John이 Server로 부터 코드를 내려받고 2. 뒤이어 Jessica가 Server로 부터 코드를 내려받고 기능을 완성해 Server로 업데이트합니다. 3. 마지막으로 John이 Server의 수정 상황을 자기 working directory에 적용합니다.` 

여기까지를 명령으로 적어보겠습니다.
```sh
1. John이 Server로 부터 코드를 내려받는 과정
$ git clone [upstream url]

2. Jessica가 Server로 부터 코드를 내려받고 기능을 완성해 Server로 업데이트
$ git clone [upstream url]
$ git add feature_file1 feature_file2 ...
$ git commit -m "add feature : A function"
$ git push origin develop

3. 마지막으로 John이 Server의 수정 상황을 자기 working directory에 적용합니다.
$ git checkout develop
$ git fetch origin develop
$ git merge 
```
위의 코드는 예시이고 여러가지 방법으로 가능합니다. 하지만 예시 코드처럼 Jessica처럼 Remote branch에 `git push`를 통해 자신의 코드를 바로 적용하는 행동은 주의해야겠습니다. 모두의 동의가 있지 않다면 반드시 `pull-request`를 적용하도록 합시다.

언제든지 [git private work flow](http://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project#Private-Small-Team)링크를 참조해 보시면 상세한 정보를 얻으실 수 있습니다.

Git hook
===
hook은 뜻 자체로는 `묶다, 잠그다` 또는 `주의를 끌다` 등으로 쓰이는 단어입니다. Git에서 말하는 hook은 그렇지만 조금 다르게 git으로 작업하는 것에 대한 `정책`을 코드로 지정해두는 것을 말합니다. 

hook에는 크게 `서버 훅(Server-side Hooks)`과 `클라이언트 훅(Client-side Hooks)`가 있습니다.

서버훅을 통해 리모트에 코드 push를 시도한 사용자를 검사할 수가 있습니다. 이를 통해 특정 사용자만 push를 허용할 수도 있고 commit 규칙에 어긋난게 있는지 검사를 수행하게 됩니다. 반면 클라이언트 훅을 통해서는 push 요청 전에 서버 쪽에서 정한 규칙에 어긋나는게 있는지 미리 검사를 수행할 수 있게 합니다. 

서버훅과 클라이언트 훅으로 할 수 있는 것들이 다양할 것 같습니다. 

그렇지만 제가 아직 이부분은 덜 파보기도 했거니와 또 이 문서의 주제에 이것에 대한 더이상의 내용을 실을 필요는 없을 것 같아 이것에 대한 내용은 생략하겠습니다.

하지만 저희가 hook을 통해 적용해야할 기능이 2가지가 있습니다.

### 1. upstream에 push 방지
`.git/hooks/pre-push`에 아래와 같이 설정합니다. ( 간단하지만 직접 작성한 쉘코드입니다. ^^* )
```sh
#!/bin/sh
remote="upstream"
for arg
do
	if [ $arg = $remote ]
		then
		echo "Restriction : Pushing to upstream, Please do Pull Request."
		exit 1
	fi
done
```

### 2. push한 코드의 rebase 방지
`.git/hooks/pre-rebase`에 아래와 같이 설정합니다.
```ruby
#!/usr/bin/env ruby

base_branch = ARGV[0]
if ARGV[1]
  topic_branch = ARGV[1]
else
  topic_branch = "HEAD"
end

target_shas = `git rev-list #{base_branch}..#{topic_branch}`.split("\n")
remote_refs = `git branch -r`.split("\n").map { |r| r.strip }

target_shas.each do |sha|
  remote_refs.each do |remote_ref|
    shas_pushed = `git rev-list ^#{sha}^@ refs/remotes/#{remote_ref}`
    if shas_pushed.split("\n").include?(sha)
      puts "[POLICY] Commit #{sha} has already been pushed to #{remote_ref}"
      exit 1
    end
  end
end
```

주의하실 점은 두 파일에 대해서 `$ chmod u+x [file name]`을 해주셔야 한다는 겁니다.

Git file lifecycle
===
git은 4가지 상태로 파일을 구분합니다.  

![git file lifecycle](http://git-scm.com/book/en/v2/book/02-git-basics/images/lifecycle.png)

1. untracked : `git log`에도 없고 `staged` 상태도 아닌 파일  ( 새로운 파일 ) 
2. tracked : `git log`에 있는 파일  (`git clone` 또는 `git pull`을 했을 때 파일들의 상태 )
3. unstaged : staging 파일에 올라가지 않은 수정된 파일 ( `git add`가 안 된 상태 )   
4. staged : staging 파일에 올라간 수정된 파일 ( `git add`된 상태 )   

Git commit history 관리 
===
보통 `$git commit -m ""`은 익숙하실 것 같습니다. 여기선 알아두면 유용한 방법들을 알아보겠습니다.

## $ git commit --amend
--amend 옵션은 커밋 메시지와 staging 파일을 직접 관리할 때 편한 명령입니다.
이 명령은 특수기능은 아니고 `.git/COMMIT_EDITMSG`파일을 에디터로 실행시켜줍니다.

사용법의 예를 들어보면 이미 파일을 수정하고 커밋을 했는데, 추가하지 않은 파일이 있다면 
```sh
$ git add feature_file
$ git commit --amend
```
으로 쉽게 추가가 가능합니다. 커밋 메시지 수정도 가능하기 때문에 유용할 것 같습니다.

## $ git rebase -i HEAD~5
`rebase` 명령을 이용하면 branch를 일렬로 합쳐주는 기능도 할 수 있지만 커밋 히스토리를 관리할 수도 있습니다.

위의 명령은 HEAD가 가리키는 커밋에서 아래 5개까지의 커밋을 조회하는 명령입니다. 이것을 통해 자기가 한 커밋을 수정할 수가 있습니다.
이걸로 할 수 있는 기능은 아래와 같습니다.

1. commit 메시지 수정   
2. commit 히스토리 순서 바꾸기
3. commit 취소하기
4. commit 여러개를 한 commit으로 묶기( 반대로도 가능 )

자세한 사용 방법은 [Git 히스토리 단장하기](http://git-scm.com/book/ko/v1/Git%EC%9D%98-%EA%B8%B0%EC%B4%88-%EC%BB%A4%EB%B0%8B-%ED%9E%88%EC%8A%A4%ED%86%A0%EB%A6%AC-%EC%A1%B0%ED%9A%8C%ED%95%98%EA%B8%B0)를 참조하시면 좋을 것 같습니다.


## 주의사항
이미 원격 저장소에 올라간 파일들에 대해서는 rebase를 시도하지 않아야 합니다. 똑같은 수정내용에 대한 중복 commit이 존재하면 history가 더려워지게 됩니다.

Git GUI tool
===
위의 기능들은 OS X사용자이면 `Source tree`를 사용하면 위의 기능 뿐 아니라 `git stash`, `git tag`, `git flow`등의 기능도 사용하실 수 있다고 합니다. 게다가 깔끔한 UI로 `workflow`를 관리할 수 있으니 `git GUI tool`을 이용하는 것도 좋은 방법일 것 같습니다.