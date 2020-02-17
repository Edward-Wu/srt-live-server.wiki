Directives
description for config file.

# 1.srt
  ## **worker_threads**
  worker threads for sls, it is recommended than threads match the count of cpu core.
  
  ## worker_connections
  the max client connection for each worker thread, please set this value according the cpu ability ;

  ## log_file
  log file name, such as logs/error.log ; 
    
  ## log_level 
  log level, include trace, debug, info, warning, error and fatal;
    
  ## stat_post_url 
  statistic info url, sls will post the statistic info with it. example: http://192.168.31.106:8001/sls/stat;

  ## stat_post_interval 
  the interval of posting the statistic info to server, unit s.
