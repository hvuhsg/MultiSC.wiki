## server config

* server config (config values for the server model)  
  * IP (ip to listing on) default: "127.0.0.1"
  * PORT (server open port) default: 84
  * QUEUE_SIZE (how many connection to hold before return connection refuse) default: 50
  * get_new_connections (Boolean var, get new connections?) default: True
  * check_black_list (Boolean var, check black list for not allowed ips or check white list for allowed ips) default: True


* companys config (config values for companys clients)  
  * new_company_values (Dict var, init info for registration) default: {"ms_list": []}


* db config (config values for databases)  
  * ip (database ip) default: "127.0.0.1"
  * port (database port) default: 27017 (mongodb port)
  * db_name (database name to connect)
  * default_name (database user name)
  * default_password (database user password)
  * virtual_db_name (virtual database name)
  * virtual_db_default_name (virtual database user name)
  * virtual_db_default_password (virtual database user password)
  * timeout (database connection timeout) default: 5000 (5 minutes)
  * USERS_TABLE_NAME (users table name (username, password))
  * USERS_INFO_TABLE_NAME (users info table name (other values))
  * MS_TABLE_NAME (mini software table name)
  * LOGS_TABLE_NAME (software logs table name)
  * COMPANYS_TABLE_NAME (companys users table name (companyname, password))
  * COMPANYS_INFO_TABLE_NAME (companys users info table name (other values))
  * FILE_INFO_TABLE (file info table name (all files info))
  * SERVERS_TABLE (servers table (connection count, is alive, ...))


* logging config (logging config values)  
  * filename (log file name) default: "server.log"
  * loggin_format (log format) default: "%(levelname)s - %(asctime)s - %(threadName)s - %(name)s: %(message)s"  
  * level (logging level) default: logging.DEBUG  
  * catch_event_level (event handler log level) default: logging.ERROR  


* monitors config (monitors config values)  
  * BlockPentestActive (Bool var, activate block pentest monitor?) default: True  
  * BlockPentestMaxErrors (how many errors before black listed) default: 10  


* protocol code config (protocol codes like 200 == 'OK')  
  * arg_not_found (argument not found in request) default: 404  
  * server_error (error in server) default: 500  
  * ok (everything is ok) default: 200  
  * format_error (the request format is wrong) default: 100  
  * argument_invalid (argument value is incorrect) default: 512  
  * db_error (error from the database) default: 969
  * action_not_allow (permission error) default: 300  


* request handler config (request handler config values)  
  * TIMEOUT_DEFAULT (connection timeout) default 200
  * MAX_RECV_IN_ONE_TIME (bytes max receiving in one package) default 8000  
  * DATA_SPLITER (split between server data and proxy data) default b"#"  
  * SECURITY (Bool var, activate connection security) default False  


* security config (security config values)  
  * CHECK_MESSAGE (security check message) default: "check"  


* system config (system config values)  
  * root_path (system root path #runtime update)
  * switch_to_root_path (Bool var, did root path updated?) default: False  
  * quick_setup_mod (Bool var, mode quick setup?) default: False  
  * debug (Bool var, debug mode?) default: False


* users config (config for users values in registration)  
  * register_ml_coin (how many ml coins user get on registration?) default: 0  
  * is_admin (Bool var, user register as admin?) default: False  
  * new_user_values (Dict var, user registration values)

