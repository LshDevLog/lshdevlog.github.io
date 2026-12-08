# Dev.log

1. GitHub에서 본인아이디.github.io 이름의 Public 저장소를 생성합니다.
2. 이 ZIP을 풀고 내부 파일과 폴더를 저장소 루트에 올립니다.
3. Settings → Pages → Deploy from a branch → main / (root) → Save.
4. _config.yml에서 title, description, author를 수정합니다.
5. _posts에 YYYY-MM-DD-slug.md 파일을 추가하고 커밋하면 자동 발행됩니다. 기존 글의 상단 YAML 양식을 참고하세요. 미래 날짜의 글은 기본적으로 발행되지 않습니다.

로컬 실행 (Ruby 및 Bundler 설치 필요): bundle install; bundle exec jekyll serve

이미지는 assets/images/에 넣고 글에서 ![설명]({{ site.baseurl }}/assets/images/example.png) 형태로 사용하세요.
공개 저장소에는 비밀 키나 공개하면 안 되는 초안을 올리지 마세요.
