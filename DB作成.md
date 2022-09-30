# DBを作成する際の手順

## usersテーブルの作成
<img width="660" alt="image" src="https://user-images.githubusercontent.com/74958006/193210679-a1f6056c-e523-4ae2-b54f-ba7f66abdad0.png">

```
create table users(
    id serial primary key,
    username varchar(64),
    password varchar(128)
);
```

## totaltitleテーブルの作成
<img width="801" alt="image" src="https://user-images.githubusercontent.com/74958006/193210882-ebe3bcf5-41cf-44ad-b398-7870bf8aae1c.png">

### テーブル作成
```
create table totaltitle 
( id serial primary key, 
title varchar(64), 
content varchar(400),
img_path varchar(100),
user_id int4 references users(id) ,  
created_at timestamp without time zone DEFAULT CURRENT_TIMESTAMP NOT NULL, 
updated_at timestamp without time zone DEFAULT CURRENT_TIMESTAMP NOT NULL );
```

### 関数の作成
```
CREATE FUNCTION set_updated_at() RETURNS TRIGGER AS $$ BEGIN IF (TG_OP = 'UPDATE') 
THEN NEW.updated_at := now(); return NEW; END IF; END; $$ LANGUAGE plpgsql;
```

### トリガーの作成
```
CREATE TRIGGER trg_tests_updated_at BEFORE UPDATE ON files FOR EACH ROW EXECUTE PROCEDURE set_updated_at();
```

以上。