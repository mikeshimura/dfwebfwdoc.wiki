#Frontendプログラムの自動生成#
それでは、下記 Sqlで新たにtest_tableを作成しましょう。
```Sql
CREATE TABLE test_table
(
  id serial NOT NULL,
  test_id character varying(30) NOT NULL,
  test_date date,
  test_timestamp timestamp without time zone,
  test_nbr integer,
  version_no integer NOT NULL,
  del_flag integer NOT NULL DEFAULT 0,
  register_datetime timestamp without time zone NOT NULL,
  register_user character varying(30) NOT NULL,
  register_process character varying(30) NOT NULL,
  update_datetime timestamp without time zone NOT NULL,
  update_user character varying(30) NOT NULL,
  update_process character varying(30) NOT NULL,
  CONSTRAINT test_table_pkey PRIMARY KEY (id),
  CONSTRAINT test_table_test_id_del_flag_key UNIQUE (test_id, del_flag)
)
```