[natural key](https://docs.djangoproject.com/en/dev/topics/serialization/#deserialization-of-natural-keys)를 이용하기 위한 옵션
---

**DB에 있는 데이터를 Natural key로 뽑아내기 ( id 없이 출력되요 )**  
`$ ./manage.py dumpdata [app name] --format=json --indent=2 --natural-foreign --natural-primary`

**DB에 있는 데이터를 Natural key로 뽑아내서 파일에 넣기**  
`$ ./manage.py dumpdata [app name] --format=json --indent=2 --natural-foreign --natural-primary > [apps]/[fixtures]/[fixture name].json`

**Fixture data 로딩하기**  
`$ ./manage.py loaddata [apps]/[fixtures]/[fixture name].json`  
`$ ./manage.py loaddata [fixture name]`

**특정 모델만 덤프하기**  
`$ ./manage.py dumpdata [app].[model] --indent=2 --natural-foreign  --natural-primary`