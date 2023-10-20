
Edit fields inside the  "   " to suit your needs.


CREATE USER 'your user name here'@'localhost' IDENTIFIED BY 'your password here' WITH MAX_QUERIES_PER_HOUR 0 MAX_CONNECTIONS_PER_HOUR 0 MAX_UPDATES_PER_HOUR 0;

GRANT ALL PRIVILEGES ON * . * TO 'your user name here'@'localhost' WITH GRANT OPTION;

CREATE DATABASE `ace_auth` DEFAULT CHARACTER SET UTF8MB4 COLLATE utf8mb4_unicode_ci;

CREATE DATABASE `ace_characters` DEFAULT CHARACTER SET UTF8MB4 COLLATE utf8mb4_unicode_ci;

CREATE DATABASE `ace_world` DEFAULT CHARACTER SET UTF8MB4 COLLATE utf8mb4_unicode_ci;


GRANT ALL PRIVILEGES ON `ace_auth` . * TO 'your user name here'@'localhost' WITH GRANT OPTION;

GRANT ALL PRIVILEGES ON `ace_characters` . * TO 'your user name here'@'localhost' WITH GRANT OPTION;

GRANT ALL PRIVILEGES ON `ace_world` . * TO 'your user name here'@'localhost' WITH GRANT OPTION;

