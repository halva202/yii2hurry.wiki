Welcome to the yii2 wiki!

- если у вас xampp, лучше залить репозиторий внутрь xampp/htdocs

After clonning (git clone  https://github.com/halva202/yii2.git) you should do:

- создать базу данных yii2advanced
localhost/phpMyAdmin:

	yii2advanced

- при помощи командной строки зайти в папку advanced, типо  cd /e/xampp/htdocs/repositories/github/halva202/yii2/advanced
cmd cd: 

- воспользоваться композером:
composer update

- написать следующее:

	init.bat

	0

	yes

	yii migrate

	yes (after my advice: No)




p.s. не забыть настроить hosts и httpd-vhosts.conf(xampp)

p.s.2 в /common/config/main.php можно раскомментировать строчку с языком

p.s.3 вроде как коммит d7d1 самый актуальный