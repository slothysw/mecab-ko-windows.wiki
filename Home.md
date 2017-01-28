환영합니다!

이 곳은 개인적 필요에 의해 리눅스에 맞춰진 아래의 소프트웨어들을 윈도우에 포팅하여 에러 없이 빌드 후 공개 배포하는 곳입니다.

[1] mecab-ko, mecab-ko-dic

[2] php-mecab : php에 mecab을 묶는 모듈입니다. 자세한 사용설명은 [php-mecab](https://github.com/rsky/php-mecab) 이곳을 참고하세요!

[1]과 [2]는 C:\mecab\ 에 압축을 해제하세요.
[3]은 php가 설치된 폴더에 그대로 압축을 해제하시고, php.ini에 아래의 내용을 추가하세요.

``extension=php_mecab.dll``

한글 형태소 분석과 관련하여 사용할 때 윈도우 환경에서 유용하게 사용하시길 바랍니다.