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
	yes

p.s.1 не забыть настроить hosts и httpd-vhosts.conf(xampp)

p.s.2 если копируем минимальную версию с гитхаба, тогда сразу cmd и делаем composer.update