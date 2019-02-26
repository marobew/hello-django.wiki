# [Django] Project1 - Hello World!

# 1. Django project 시작

- 가상환경이 켜진 상태에서 프로젝트를 만듭니다. 

## 1.1. 가상환경 켜기

- 장고 프로젝트를 시작하려면 가장 먼저 가상환경을 켜야 합니다. 
- 꼭 터미널 경로에 `myvenv` 폴더가 있는 위치에서 진행해야 합니다. 

```bash
source myvenv/Scripts/Activate # source는 .으로 대체 가능

```

![가상환경 켜기](C:\Users\boram\OneDrive\사진\Screenshots\가상환경 켜기.png)

## 1.2. Project 생성

- 반드시 가상환경이 활성화 된 상태에서 작업해야합니다. 

```bash
django-admin startproject project_name

```

![프로젝트 생성](C:\Users\boram\OneDrive\사진\Screenshots\프로젝트 생성.png)

- 프로젝트를 생성한 후에는 그 폴더 안으로 터미널 경로를 이동합니다. 

```bash
cd project_name

```

![터미널 경로 이동](C:\Users\boram\OneDrive\사진\Screenshots\터미널 경로 이동.png)

## 1.3. Django 서버 작동시키기

```bash
python manage.py runserver

```

- 서버를 끄려면 서버가 실행중인 터미널창에 `ctrl` + `c`를 누르면 됩니다. 

# 2. App 만들기

- `app`은 프로젝트의 구성 단위입니다. `app`이 `project`의 작은 부분들이고, `app`이 모인 것이 `project` 라고 생각하면 됩니다. 

  ### 작업순서 (외우면 좋음)

  1. `setting.py`  : project에게 app의 존재 알리기
  2. `templates`  : views.py에서 처리된 데이터를 받아 사용자에게 화며을 보여줌
  3. `views.py`  : 데이터를 처리하는 함수 작성
  4. `urls.py`  : 요청에 맞는 함수를 views.py에서 찾아 요청 전달

## 2.1. App 생성

- `app`을 만들 때 명령을 내리는 경로를 잘 확인하세요. `app`은 어디에 만들어도 상관 없지만, 편의를 위해 `manage.py` 가 있는 폴더에 명령을 내리는 것을 추천합니다. 

```bash
python manage.py startapp app_name

```

![앱 생성](C:\Users\boram\OneDrive\사진\Screenshots\앱 생성.png)

## 2.2. Project에 App의 존재 알리기 : settings.py

- `app`을 생성하여도 `project`는 그 `app`의 존재를 모릅니다. 그래서 `app`을 만들었다고 등록해주는 절차가 필요합니다. 
- `app_name.apps.App_nameConfig` 라고 적어줍니다. 
- 작업을 마치고 나면 `project`가 `app_name`이라는 `app`의 존재를 인식합니다. 

```python
# project_name/settings.py

INSTALLED_APPS = [
    '<app_name>.apps.<App_name>Config',	# app 추가
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]

```

![settings.py](C:\Users\boram\OneDrive\사진\Screenshots\settings.py.png)

# 3. Template 만들기

- `template`은 유저가 보는 화면(html)이라 생각하면 됩니다. 
- `app`폴더 안에 `templates`라는 폴더를 만들고 그 안에 `html`파일을 만들면 됩니다. 
- `views.py`에서 처리된 데이터를 받아 사용자에게 화면을 보여줍니다. 

```html
# app_name/templates/page_name.html

<h1>hello world!</h1>

```

![page_name.html](C:\Users\boram\OneDrive\사진\Screenshots\page_name.html.png)

# 4. 앱 기능 구현하기 : views.py에 함수 만들기

- `app`의 기능을 구현하는 부분이 `views.py`입니다. 
- 데이터를 처리하는 함수를 작성합니다. 
- 유저에게 보여질 화면(html)이 언제, 어떻게 처리될지 알려주는 함수를 작성합니다. 

```python
# app_name/views.py

from django.shortcuts import render

def page_name(request):
    return render(request, 'page_name.html')

```

![views.py](C:\Users\boram\OneDrive\사진\Screenshots\views.py.png)

# 5. URL 요청을 views에 연결하기 : urls.py

- `urls.py`는 요청에 맞는 함수를 `views.py`에서 찾아 요청을 전달합니다. 
- 내가 만든 `html`이 어떤  url을 입력했을 때 뜨게 할지를 결정합니다. 

```python
# project_name/urls.py

from django.contrib import admin
from django.urls import path
import app_name.views		# urls.py에서 app폴더 안에 있는 views.py를 읽어옴

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', app_name.views.page_name, name='page_name'),
]

```

![urls.py](C:\Users\boram\OneDrive\사진\Screenshots\urls.py.png)

- `path`는 3가지의 인수를 받습니다.  `path(route, 함수, path_name)`
  - `route` : 도메인 뒤에 붙는 url 부분
  - `함수` : 연결하고 싶은 views안에 정의된 함수(hello폴더 안에 views파일 안에 home이라고 정의된 함수를 실행시키겠다는 말)
  - `path_name` : path의 이름으로,  함수이름과 path의 이름을 일치시켜주는게 정신겅강에 이로움