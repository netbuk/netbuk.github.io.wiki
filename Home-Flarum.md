Damit man [Flarum](http://flarum.org/) auf einem Uberspace installieren kann, ist Composer von Nöten.
Standardmäßig ist der nicht installiert, was wir mit

    curl -sS https://getcomposer.org/installer | php -- --filename=composer --install-dir=$HOME/bin

nach holen.
Wenn alles richtig durchläuft bekommt ihr folgende Ausgabe 

    All settings correct for using Composer
    Downloading...
    
    Composer successfully installed to: /home/username/bin/composer
    Use it: php /home/username/bin/composer

und kontrollieren könnt ihr die Installation mit 

    composer about

Dies sollte euch dann so etwas auswerfen

    Composer - Package Management for PHP
    Composer is a dependency manager tracking local dependencies of your projects and libraries.
    See https://getcomposer.org/ for more information.

Kleiner Hinweis für später.
Composer automatisch Aktualisieren mit

    composer self-update


So kommen wir jetzt zu Flarum.
Die Installation ist jetzt ein Klacks. Mit 

    php composer.phar create-project flarum/flarum --stability=beta

im entsprechenden Verzeichnis (z.B. /var/www/virtual/BENUTZERNAME/SUBDOMAIN) installiert ihr Flarum.
Anschließend ruft ihr die (Sub)Domain auf und es sollte eine Konfiguration-/Installationseite erscheinen.
Da Uberspace derzeit noch mit CentOS 6 läuft, benötigt ihr anstelle der MySQL DB eine MariaDB. CentOS 6 hat MySQL 5.1 am Start, Flarum benötigt aber v5.5, was erst mit CentOS 7 kommt. Daher geht gemäß dem [Uberspace-Wiki > MySQL](https://wiki.uberspace.de/database:mysql) zur Einrichtung MariaDB vor.

Nachdem ihr MariaDB eingerichtet habt, könnt ihr die Datenfelder ausfüllen und die Installation sollte reibungslos durchlaufen. 
**Denkt bei Nutzung einer Subdomain daran, in der .htaccess ``RewriteBase /`` einzutragen, sonst bekommt ihr 500 Fehlermeldungen.

### Extensions
Um Erweiterungen, wie z.B. Sprachpackete, zu installieren, geht ihr wie folgt vor.
Ihr loggt euch per SSH auf euren Uberspace und wechselt in das Verzeichnis von Flarum. Anschließend führt ihr den entsprechenden Composer-Befehl aus.
Für das deutsche Sprachpaket wäre das

    composer require cbmainz/flarum-de

Anschließend einfach im Administrationsbereich die Sprache umstellen.

Weitere Extensions findet ihr unter [Flarum > Extensions](https://discuss.flarum.org/t/extensions).

### Beta
Bitte denkt dran, das Flarum noch in einer Beta ist und ihr auf dem Uberspace eine Übergangslösung mit MariaDB nutzt!