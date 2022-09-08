## Code style:
* Python - [PEP8](https://pythonworld.ru/osnovy/pep-8-rukovodstvo-po-napisaniyu-koda-na-python.html)
  * Spaces between math operators, after commas, etc.
  * **Max line length - 100 symbols**
  * Use snake_case for functions
  * Use CamelCase for classes
  * Use spaces to separate logical parts of code
  * Use comments where it is necessary
  * Functions should do only one thing
  * Using class based views for Django
  * **Write documentation for your code**

* JS - [JS Code style](https://learn.javascript.ru/coding-style)

***
## Branches naming rules:
* **master - production branch**
* **develop - development branch (default)**
* feature/feature_name-#123 (#123 is issue number)
* bugfix/bug_name-#666 (#666 is bug issue number, bugfix/ for development bugs)
* hotfix/production_bug_name-#666 (hotfix/ for production bugs)
* other branches:
  * devops/... - Linux, Docker, etc.
  * seo/... - Metrica, Webmaster, etc.
  * tests/... - Django tests