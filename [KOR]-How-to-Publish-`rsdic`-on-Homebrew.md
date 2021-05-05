# 개요
두가지 방법이 있는듯. 여기서는 2번을 할 예정. Publish대상은 RUST 프로젝트라고 가정. (https://github.com/jihuun/rsdic)   

1. homebrew-core 에 등록 (PR 보내면 되는듯)  
그 뒤에 `brew install <my-project>` 로 설치가능   
https://github.com/Homebrew/homebrew-core  
    - 참고 링크: https://docs.brew.sh/Adding-Software-to-Homebrew   

2. brew tap 으로 repo를 추가할수 있게함.  
Tap 은 homebrew에서 제공하는 third-party 저장소를 등록하는 방법이다.  
그 뒤에 아래와 같은 방법으로 설치가능.
    ```sh
    brew tap jihuun/rsdic
    brew install rsdic
    ```
    - 참고 링크: https://federicoterzi.com/blog/how-to-publish-your-rust-project-on-homebrew/  



# 바이너리 생성 및 release

- `rsdic-mac.tar.gz` 생성  
```sh
cargo build --release
cd target/release
tar -zcvf rsdic.tar.gz rsdic
```
homebrew `Formula`에서 *.tar.gz 로 압축된 바이너리를 필요로함. 

- sha256 해쉬 생성 - 추후 homebrew `Formula`에 추가해야함.
```sh
$ shasum -a 256 rsdic.tar.gz 
f65f3265654fd662fd37334122cd2f97f3b85de12969dae81d0484f30cebeceb  rsdic.tar.gz
```
- 바이너리 링크가 필요하고 깃헙 릴리즈에 <my-project>.tar.gz  바이너리 업로드. 아래와 같이 링크 생성됨.  
https://github.com/jihuun/rsdic/releases/download/v0.1.0/rsdic.tar.gz


# `homebrew-rsdic` Github repo 생성 및 로컬에 clone
저장소 이름을 homebrew-<projectname> 으로 해야함. [네이밍 컨벤션 참고](https://docs.brew.sh/Taps#repository-naming-conventions-and-assumptions)

# `Formula` 작성 및 push
아래와 같은 디렉터리 구조이어야함.  Formula는 Ruby 파일인데 딱히 Ruby지식을 필요로 하지는 않음.  

```
- Formula/
	- <projectname>.rb
- README.md
```

- Formula/rsdic.rb
```rb
# Documentation: https://docs.brew.sh/Formula-Cookbook
#                https://rubydoc.brew.sh/Formula
# PLEASE REMOVE ALL GENERATED COMMENTS BEFORE SUBMITTING YOUR PULL REQUEST!
class Rsdic < Formula
  desc "A eng-kor dictionary for the terminal users"
  homepage "https://github.com/jihuun/rsdic"
  url "https://github.com/jihuun/rsdic/releases/download/v0.1.0/rsdic.tar.gz"
  sha256 "f65f3265654fd662fd37334122cd2f97f3b85de12969dae81d0484f30cebeceb"
  version "0.1.0"

  def install
    bin.install "rsdic"
  end 
end
```

- commit  생성하고 push  
https://github.com/jihuun/homebrew-rsdic/commit/a02f6db3f50a5111ade52e2f31f3c963f97db844

이제 완료됨!

# 패키지 설치해보기

```sh
 $ brew tap jihuun/rsdic

==> Tapping jihuun/rsdic
Cloning into '/usr/local/Homebrew/Library/Taps/jihuun/homebrew-rsdic'...
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (4/4), done.
remote: Total 5 (delta 0), reused 5 (delta 0), pack-reused 0
Unpacking objects: 100% (5/5), done.
Tapped 1 formula (29 files, 24.2KB).
```

```sh
 $ brew install rsdic

==> Installing rsdic from jihuun/rsdic
==> Downloading https://github.com/jihuun/rsdic/releases/download/v0.1.0/rsdic.tar.gz
==> Downloading from https://github-releases.githubusercontent.com/364442112/3c316f00-adc4-11eb-88cd-b249eab44c28?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Crede
######################################################################## 100.0%

```


# 추후 업데이트
새 버전 릴리즈시 homebrew-rsdic repo에서 rsdic.rb 파일에 내용을 업데이트 하여 반영하면 됨. Travis등으로 자동화 하면 좋을듯.  

