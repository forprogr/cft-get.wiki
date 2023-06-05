### Описание

На основе двух источников позволяет создать diff-файлы сравнения текстовых представлений исходного кода. С возможностью сохранения на диск так же текстового представления исходного кода из обоих источников, как в виде текстовых файлов, так и в виде .zip-архива.

#### Варианты сравнения источников: 
- Хранилище (файлы .mdb и .pck) И схема_БД 
- Хранилище_1 (файлы .mdb и .pck) И Хранилище_2 (файлы .mdb и .pck)
- Схема_БД_1 И схема_БД_2 

### Формальное описание:
- `cft-get diff [{--out-dir|-o} <src_out_dir>] {--scheme|-s} <usr_name>/<usr_password>@<db_host>:<db_port>:<db_service> {-m|--mdb} <mdb_file> {-m2|--mdb2} <mdb_file2> [{--zip-name|-zn} <zip_file_name>] [{--save-src|-src}]`

- `cft-get diff [{--out-dir|-o} <src_out_dir>] {-m|--mdb} <mdb_file> {-m2|--mdb2} <mdb_file2> [{--zip-name|-zn} <zip_file_name>] [{--save-src|-src}]`

- `cft-get diff [{--out-dir|-o} <src_out_dir>] {--scheme|-s} <usr_name>/<usr_password>@<db_host>:<db_port>:<db_service> {-m|--mdb} <mdb_file> [{--zip-name|-zn} <zip_file_name>] [{--save-src|-src}]`

- `cft-get diff [{--out-dir|-o} <src_out_dir>] {-p|--pck} <pck_file> {--scheme|-s} <usr_name>/<usr_password>@<db_host>:<db_port>:<db_service> {-m|--mdb} <mdb_file> {-m2|--mdb2} <mdb_file2> [{--zip-name|-zn} <zip_file_name>] [{--save-src|-src}]`

- `cft-get diff [{--out-dir|-o} <src_out_dir>] {-p|--pck} <pck_file> {-m|--mdb} <mdb_file> {-m2|--mdb2} <mdb_file2> [{--zip-name|-zn} <zip_file_name>] [{--save-src|-src}]`

- `cft-get diff [{--out-dir|-o} <src_out_dir>] {-p|--pck} <pck_file> {--scheme|-s} <usr_name>/<usr_password>@<db_host>:<db_port>:<db_service> {-s2|--scheme2} <scheme2> [{--zip-name|-zn} <zip_file_name>] [{--save-src|-src}]`

- `cft-get diff [{--out-dir|-o} <src_out_dir>] {-p|--pck} <pck_file> {--scheme|-s} <usr_name>/<usr_password>@<db_host>:<db_port>:<db_service> {-m|--mdb} <mdb_file> [{--zip-name|-zn} <zip_file_name>] [{--save-src|-src}]`

### Описание параметров:

- `{-m|--mdb} <mdb_file>` - Файл хранилища .mdb
- `{-m2|--mdb2} <mdb_file2>` - Файл второго хранилища .mdb
- `{--out-dir|-o} <src_out_dir>` - Каталог сохранения файлов. (_Примечание:_ Каталог <src_out_dir> предварительно существовать не должен)
- `{-p|--pck} <pck_file>` - Файл измененных объектов хранилища .pck (_Примечание:_ если этот параметр не используется файл .pck все равно должен присутствовать в каталоге с файлом <mdb_file> и иметь то же имя, что и файл <mdb_file>)  
- `{--save-src|-src}` - Cохранять исходники сравниваемых файлов на диск
- `{--scheme|-s} <scheme_params>` - Параметры соединения со схемой БД в формате <usr_name>/<usr_password>@<db_host>:<db_port>:<db_service>
- `{-s2|--scheme2} <scheme_params2>` - Параметры соединения со второй схемой БД в формате: <usr_name>/<usr_password>@<db_host>:<db_port>:<db_service>
- `{--zip-name|-zn} <zip_file_name>` - Название файла создаваемого zip-архива

### Примеры:

- Сравнение двух хранилищ (файлы .mdb и .pck) "c:\mdb\mdb_file1.mdb" и "c:\mdb\mdb_file2.mdb" с опорой на схему БД (Пользователь: "ibs"; Пароль: "psswrd"; IP-адрес схемы: "11.10.10.127"; Порт: "1521"; Название сервиса/TNS-name: "oracl_dev") для разнесения исходных кодов в правильные согласно структуры БД каталоги. С результатом сохраненном в каталоге "c:\mdb\src" и с архивом текстовых представлений сравниваемых объектов "c:\mdb\src\zip_file_src.zip"

`java.exe –jar cft-get.jar diff --out-dir "c:\mdb\src" --scheme "ibs/psswrd@11.10.10.127:1521:oracl_dev" --mdb "c:\mdb\mdb_file1.mdb" --mdb2 "c:\mdb\mdb_file2.mdb" --zip-name "zip_file_src.zip" --save-src`

- Сравнение двух хранилищ (файлы .mdb и .pck) "c:\mdb\mdb_file1.mdb" и "c:\mdb\mdb_file2.mdb" без опоры на схему БД

`java.exe –jar cft-get.jar diff --out-dir "c:\mdb\src" --mdb "c:\mdb\mdb_file1.mdb" --mdb2 "c:\mdb\mdb_file2.mdb"`

- Сравнение схемы БД (Пользователь: "ibs"; Пароль: "psswrd"; IP-адрес схемы: "11.10.10.127"; Порт: "1521"; Название сервиса/TNS-name: "oracl_dev") хранилищ (файлы .mdb и .pck) с хранилищем "c:\mdb\mdb_file1.mdb" 

`java.exe –jar cft-get.jar diff --out-dir "c:\mdb\src" --scheme "ibs/psswrd@11.10.10.127:1521:oracl_dev" --mdb "c:\mdb\mdb_file1.mdb"`

- Сравнение двух хранилищ (файлы .mdb и .pck) "c:\mdb\mdb_file1.mdb" и "c:\mdb\mdb_file2.mdb" без опоры на схему БД. Сравниваются только объекты указанные в "c:\mdb\my_pck_file.pck"

`java.exe –jar cft-get.jar diff --out-dir "c:\mdb\src" --pck "c:\mdb\my_pck_file.pck" --mdb "c:\mdb\mdb_file1.mdb" --mdb2 "c:\mdb\mdb_file2.mdb"`

- Сравнение схемы БД (Пользователь: "ibs"; Пароль: "psswrd"; IP-адрес схемы: "11.10.10.127"; Порт: "1521"; Название сервиса/TNS-name: "oracl_dev") и схемы_2 БД (Пользователь: "ibs"; Пароль: "psswrd"; IP-адрес схемы: "11.10.10.12"; Порт: "1521"; Название сервиса/TNS-name: "oracl_prod"). Сравниваются только объекты указанные в "c:\mdb\my_pck_file.pck"

`java.exe –jar cft-get.jar diff --out-dir "c:\mdb\src" --pck "c:\mdb\my_pck_file.pck" --scheme "ibs/psswrd@11.10.10.127:1521:oracl_dev" --scheme2  "ibs/psswrd@11.10.10.12:1521:oracl_prod"`