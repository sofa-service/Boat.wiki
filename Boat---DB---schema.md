## User
```sql
CREATE TABLE IF NOT EXISTS users (
      id         bigint(20) UNSIGNED NOT NULL,
      name       varchar(255) NOT NULL DEFAULT '',
      email      varchar(255) NOT NULL DEFAULT '',
      gender     enum('male', 'female', 'other') NOT NULL DEFAULT 'other',
      birthday   date NOT NULL DEFAULT '0000-00-00',
      updated_at int(10) UNSIGNED NOT NULL,
      PRIMARY KEY (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```