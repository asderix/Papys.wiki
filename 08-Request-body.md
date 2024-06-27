# Request class
A request object is created for each client request. This is passed to the action and hook function and is also expected back by these. Requests must always be treated as read-only. It contains information about the request. Exceptions are, for example, an initial hook, where the path property can be adjusted if necessary. Or another hook that supplements or changes path_variables. In addition, it is not recommended to make changes to the request object during the course of the DAG. Request has the following properties:

* path
* body_raw
* body_json
* body_str
* body_stream
* logger: PLogger
* path_variables
* process_data
* start_time
* process_id
* global_config
* server_name
* gateway_interface
* server_port
* remote_host
* content_length
* script_name
* server_protocol
* server_software
* request_method
* query_string
* query_string_dict
* remote_addr
* content_type
* http_host
* http_user_agent
* http_accept
* http_accept_language
* http_accept_encoding
* http_connection
* http_cookie
* parsed_cookie
* http_upgrade_insecure_requests
* http_sec_fetch_dest
* http_sec_fetch_mode
* http_sec_fetch_site
* http_sec_fetch_user
* http_priority
* user_info

The most important of these are documented elsewhere.