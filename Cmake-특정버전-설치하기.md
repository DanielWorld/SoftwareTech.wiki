1. 설치하고 하는 버전과 일치하는 cmake.rb commit history 를 살펴본다. <br>
[link](https://github.com/Homebrew/homebrew-core/commits/master?after=edd5181cb7ee668336fd5c3e84678f6e34a976dd+69&branch=master&path%5B%5D=Formula&path%5B%5D=cmake.rb&qualified_name=refs%2Fheads%2Fmaster)
<img width="565" alt="1" src="https://user-images.githubusercontent.com/9348174/223658430-2f1fe854-293b-441d-be48-20deb071dde7.png">


2. 해당 commit 값 가져오기

<img width="534" alt="2" src="https://user-images.githubusercontent.com/9348174/223657589-353870aa-4b96-4b79-a306-b2a41185a076.png">

3. URL 생성
https://raw.githubusercontent.com/Homebrew/homebrew-core/{commit 값}/Formula/cmake.rb
예시 : https://raw.githubusercontent.com/Homebrew/homebrew-core/481056b12a782e11b43670f406b1674b05990d0d/Formula/cmake.rb

4. 아래 stackoverflow 순서대로 brew 설치를 진행
: https://stackoverflow.com/questions/67781625/install-cmake-3-19-2-with-homebrew/67864951#67864951
