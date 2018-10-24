Package cairomm-1.0 was not found in the pkg-config search path.
Perhaps you should add the directory containing `cairomm-1.0.pc'
to the PKG_CONFIG_PATH environment variable
No package 'cairomm-1.0' found

Solution:
apt-get install libcairomm-1.0-dev
----------------

rtbkit@rtbkit2:~/rtbkit/rtbkit$ make rtbkit_integration_test NODEJS_ENABLED=0
make: *** No rule to make target `rtbkit_integration_test'.  Stop.
rtbkit@rtbkit2:~/rtbkit/rtbkit$ 
rtbkit@rtbkit2:~/rtbkit/rtbkit$ cd ..
rtbkit@rtbkit2:~/rtbkit$ make rtbkit_integration_test NODEJS_ENABLED=0
build/x86_64/tests/rtbkit_integration_test
FD limit too low: 1024/4096 smaller than recommended 65535
FD limit raised to: 4096
starting redis temporary server under unique path build/x86_64/tmp/redis-temporary-server-5500-1
running redis
5504:M 24 Oct 15:05:52.982 # You requested maxclients of 10000 requiring at least 10032 max file descriptors.
5504:M 24 Oct 15:05:52.982 # Server can't set maximum open files to 10032 because of OS error: Operation not permitted.
5504:M 24 Oct 15:05:52.982 # Current maximum open files is 4096. maxclients has been reduced to 4064 to compensate for low ulimit. If you need higher maxclients increase 'ulimit -n'.
address is build/x86_64/tmp/redis-temporary-server-5500-1/redis-socket
                _._                                                  
           _.-``__ ''-._                                             
      _.-``    `.  `_.  ''-._           Redis 999.999.999 (0d179d17/0) 64 bit
  .-`` .-```.  ```\/    _.,_ ''-._                                   
 (    '      ,       .-`  | `,    )     Running in standalone mode
 |`-._`-...-` __...-.``-._|'` _.-'|     Port: 0
 |    `-._   `._    /     _.-'    |     PID: 5504
  `-._    `-._  `-./  _.-'    _.-'                                   
 |`-._`-._    `-.__.-'    _.-'_.-'|                                  
 |    `-._`-._        _.-'_.-'    |           http://redis.io        
  `-._    `-._`-.__.-'_.-'    _.-'                                   
 |`-._`-._    `-.__.-'    _.-'_.-'|                                  
 |    `-._`-._        _.-'_.-'    |                                  
  `-._    `-._`-.__.-'_.-'    _.-'                                   
      `-._    `-.__.-'    _.-'                                       
          `-._        _.-'                                           
              `-.__.-'                                               

5504:M 24 Oct 15:05:52.987 # WARNING: The TCP backlog setting of 511 cannot be enforced because /proc/sys/net/core/somaxconn is set to the lower value of 128.
5504:M 24 Oct 15:05:52.987 # Server started, Redis version 999.999.999
5504:M 24 Oct 15:05:52.987 # WARNING overcommit_memory is set to 0! Background save may fail under low memory condition. To fix this issue add 'vm.overcommit_memory = 1' to /etc/sysctl.conf and then reboot or run the command 'sysctl vm.overcommit_memory=1' for this to take effect.
5504:M 24 Oct 15:05:52.987 # WARNING you have Transparent Huge Pages (THP) support enabled in your kernel. This will create latency and memory usage issues with Redis. To fix this issue run the command 'echo never > /sys/kernel/mm/transparent_hugepage/enabled' as root, and add it to your /etc/rc.local in order to retain the setting after a reboot. Redis must be restarted after THP is disabled.
5504:M 24 Oct 15:05:52.987 * The server is now ready to accept connections at ./redis-socket
bound tcp for http port 15000
2018-10-24 15:05:53.702 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources ZmqNamedEndpoint::socket
2018-10-24 15:05:53.706 ZMQ connecting to monitor/zeromq
2018-10-24 15:05:53.706 ZMQ connected to tcp://rtbkit2.localdomain:15100
bound tcp for http port 15200
2018-10-24 15:05:53.708 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources ZmqNamedEndpoint::socket
2018-10-24 15:05:53.708 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources ZmqNamedEndpoint::socket
2018-10-24 15:05:53.708 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources ZmqNamedEndpoint::socket
2018-10-24 15:05:53.708 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources ZmqNamedEndpoint::socket
2018-10-24 15:05:53.709 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources ZmqNamedEndpoint::socket
2018-10-24 15:05:53.709 MasterBanker successfully loaded accounts
bound tcp for http port 15500
bankerAddr: http://0.0.0.0:15500
2018-10-24 15:05:53.711 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources ZmqNamedEndpoint::socket
2018-10-24 15:05:58.714 ZMQ connecting to masterBanker/zeromq
2018-10-24 15:05:58.715 ZMQ connected to tcp://rtbkit2.localdomain:15600
2018-10-24 15:05:58.720 PostAuctionService Creating SimpleEventMatcher
2018-10-24 15:05:58.721 PostAuctionService No logger is set for post auction
2018-10-24 15:05:58.721 ZMQ connecting to agentConfigurationService/listen
2018-10-24 15:05:58.721 ZMQ connected to tcp://rtbkit2.localdomain:15400
2018-10-24 15:05:58.722 ZMQ connecting to monitor/zeromq
2018-10-24 15:05:58.722 ZMQ connected to tcp://rtbkit2.localdomain:15100
2018-10-24 15:05:58.722 SlaveBanker Sync Rate: 1
2018-10-24 15:05:58.722 SlaveBanker Spend Rate: {"USD/1M":100000}
2018-10-24 15:05:58.723 ZMQ connecting to masterBanker/zeromq
2018-10-24 15:05:58.723 ZMQ connected to tcp://rtbkit2.localdomain:15600
got new listener \x00\xf4\xb0\xdcQ
2018-10-24 15:05:58.724 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources ZmqNamedEndpoint::socket
2018-10-24 15:05:58.724 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources ZmqNamedEndpoint::socket
2018-10-24 15:05:58.724 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources ZmqNamedEndpoint::socket
2018-10-24 15:05:58.725 ZMQ connecting to monitor/zeromq
2018-10-24 15:05:58.725 ZMQ connected to tcp://rtbkit2.localdomain:15100
2018-10-24 15:05:58.726 ZMQ connecting to monitor/zeromq
2018-10-24 15:05:58.726 ZMQ connected to tcp://rtbkit2.localdomain:15100
2018-10-24 15:05:58.726 SlaveBanker Sync Rate: 1
2018-10-24 15:05:58.726 SlaveBanker Spend Rate: {"USD/1M":100000}
2018-10-24 15:05:58.726 ZMQ connecting to masterBanker/zeromq
2018-10-24 15:05:58.727 ZMQ connected to tcp://rtbkit2.localdomain:15600
2018-10-24 15:05:58.727 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources ZmqNamedEndpoint::socket
2018-10-24 15:05:58.728 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources ZmqNamedEndpoint::socket
2018-10-24 15:05:58.728 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:58.728 ZMQ connecting to pal1/events
2018-10-24 15:05:58.728 ZMQ connected to tcp://rtbkit2.localdomain:15700
2018-10-24 15:05:58.728 ZMQ connecting to agentConfigurationService/listen
2018-10-24 15:05:58.728 ZMQ connected to tcp://rtbkit2.localdomain:15400
2018-10-24 15:05:58.729 PostAuctionService Error unroutable message: ??
2018-10-24 15:05:58.730 ZMQ connecting to monitor/zeromq
2018-10-24 15:05:58.730 ZMQ connected to tcp://rtbkit2.localdomain:15100
2018-10-24 15:05:58.730 ZMQ connecting to monitor/zeromq
2018-10-24 15:05:58.730 ZMQ connected to tcp://rtbkit2.localdomain:15100
2018-10-24 15:05:58.730 SlaveBanker Sync Rate: 1
2018-10-24 15:05:58.731 SlaveBanker Spend Rate: {"USD/1M":100000}
2018-10-24 15:05:58.731 ZMQ connecting to masterBanker/zeromq
2018-10-24 15:05:58.731 ZMQ connected to tcp://rtbkit2.localdomain:15600
2018-10-24 15:05:58.731 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:58.732 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources ZmqNamedEndpoint::socket
2018-10-24 15:05:58.732 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources ZmqNamedEndpoint::socket
2018-10-24 15:05:58.732 ZMQ connecting to pal1/events
2018-10-24 15:05:58.732 ZMQ connected to tcp://rtbkit2.localdomain:15700
2018-10-24 15:05:58.732 ZMQ connecting to agentConfigurationService/listen
2018-10-24 15:05:58.732 ZMQ connected to tcp://rtbkit2.localdomain:15400
2018-10-24 15:05:58.732 PostAuctionService Error unroutable message: ??
got new listener \x00\xf4\xb0\xdcR
got new listener \x00\xf4\xb0\xdcS
listening on hostname localhost port 16100
listening on hostname localhost port 16101
2018-10-24 15:05:58.740 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:58.740 ZMQ connecting to pal1/events
2018-10-24 15:05:58.740 ZMQ connected to tcp://rtbkit2.localdomain:15700
listening on hostname 0.0.0.0 port 12340
listening on hostname 0.0.0.0 port 12341
2018-10-24 15:05:58.741 PostAuctionService Error unroutable message: ??
2018-10-24 15:05:58.746 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:58.746 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:58.746 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:58.746 ZMQ connecting to router2/agents
2018-10-24 15:05:58.746 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:58.747 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:58.747 ZMQ connecting to router1/agents
agent testAgent0_5500 connected to router
2018-10-24 15:05:58.747 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:58.747 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:58.747 ZMQ connecting to pal1/agents
agent testAgent0_5500 connected to router
2018-10-24 15:05:58.747 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
got new agent testAgent0_5500
got configuration message testAgent0_5500
got configuration message testAgent0_5500
got configuration message testAgent0_5500
got configuration message testAgent0_5500
got configuration message testAgent0_5500
********* calling addSpendAccount for testCampaign0:testStrategy0 for SlaveBanker pal1
got configuration message testAgent0_5500
2018-10-24 15:05:58.762 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:58.762 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:58.762 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:58.762 ZMQ connecting to router2/agents
2018-10-24 15:05:58.762 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:58.763 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:58.763 ZMQ connecting to router1/agents
2018-10-24 15:05:58.763 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:58.763 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:58.763 ZMQ connecting to pal1/agents
********* calling addSpendAccount for testCampaign0:testStrategy0 for SlaveBanker router2
********* calling addSpendAccount for testCampaign0:testStrategy0 for SlaveBanker router1
2018-10-24 15:05:58.763 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
agent testAgent1_5500 connected to router
agent testAgent1_5500 connected to router
got new agent testAgent1_5500
got configuration message testAgent1_5500
got configuration message testAgent1_5500
got configuration message testAgent1_5500
got configuration message testAgent1_5500
got configuration message testAgent1_5500
********* calling addSpendAccount for testCampaign1:testStrategy1 for SlaveBanker pal1
got configuration message testAgent1_5500
2018-10-24 15:05:58.781 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:58.782 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:58.782 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:58.782 ZMQ connecting to router2/agents
2018-10-24 15:05:58.782 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:58.782 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:58.782 ZMQ connecting to router1/agents
2018-10-24 15:05:58.782 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:58.782 ZMQ Trace connecting to pal1 / pal1
********* calling addSpendAccount for testCampaign1:testStrategy1 for SlaveBanker router2
********* calling addSpendAccount for testCampaign1:testStrategy1 for SlaveBanker router1
2018-10-24 15:05:58.783 ZMQ connecting to pal1/agents
2018-10-24 15:05:58.783 ZMQ connected to tcp://rtbkit2.localdomain:15800
agent testAgent2_5500 connected to router
BiddingAgent is connected to post auction service pal1
agent testAgent2_5500 connected to router
got new agent testAgent2_5500
got configuration message testAgent2_5500
got configuration message testAgent2_5500
got configuration message testAgent2_5500
got configuration message testAgent2_5500
got configuration message testAgent2_5500
********* calling addSpendAccount for testCampaign2:testStrategy2 for SlaveBanker pal1
got configuration message testAgent2_5500
2018-10-24 15:05:58.799 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:58.799 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:58.799 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:58.800 ZMQ connecting to router2/agents
2018-10-24 15:05:58.800 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:58.800 ZMQ Trace connecting to router1 / router1
********* calling addSpendAccount for testCampaign2:testStrategy2 for SlaveBanker router2
2018-10-24 15:05:58.800 ZMQ connecting to router1/agents
agent testAgent3_5500 connected to router
2018-10-24 15:05:58.801 ZMQ connected to tcp://rtbkit2.localdomain:16000
got new agent testAgent3_5500
BiddingAgent is connected to router router1
2018-10-24 15:05:58.801 ZMQ Trace connecting to pal1 / pal1
********* calling addSpendAccount for testCampaign2:testStrategy2 for SlaveBanker router1
2018-10-24 15:05:58.801 ZMQ connecting to pal1/agents
agent testAgent3_5500 connected to router
2018-10-24 15:05:58.802 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
got configuration message testAgent3_5500
got configuration message testAgent3_5500
got configuration message testAgent3_5500
got configuration message testAgent3_5500
got configuration message testAgent3_5500
********* calling addSpendAccount for testCampaign3:testStrategy3 for SlaveBanker pal1
got configuration message testAgent3_5500
2018-10-24 15:05:58.817 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:58.818 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:58.818 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:58.818 ZMQ connecting to router2/agents
2018-10-24 15:05:58.818 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:58.818 ZMQ Trace connecting to router1 / router1
********* calling addSpendAccount for testCampaign3:testStrategy3 for SlaveBanker router2
2018-10-24 15:05:58.818 ZMQ connecting to router1/agents
agent testAgent4_5500 connected to router
2018-10-24 15:05:58.819 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:58.819 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:58.819 ZMQ connecting to pal1/agents
********* calling addSpendAccount for testCampaign3:testStrategy3 for SlaveBanker router1
2018-10-24 15:05:58.819 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
agent testAgent4_5500 connected to router
got new agent testAgent4_5500
got configuration message testAgent4_5500
got configuration message testAgent4_5500
got configuration message testAgent4_5500
got configuration message testAgent4_5500
got configuration message testAgent4_5500
********* calling addSpendAccount for testCampaign4:testStrategy4 for SlaveBanker pal1
got configuration message testAgent4_5500
2018-10-24 15:05:58.833 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:58.833 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:58.833 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:58.833 ZMQ connecting to router2/agents
2018-10-24 15:05:58.833 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:58.833 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:58.833 ZMQ connecting to router1/agents
2018-10-24 15:05:58.833 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:58.833 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:58.833 ZMQ connecting to pal1/agents
2018-10-24 15:05:58.834 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign4:testStrategy4 for SlaveBanker router1
********* calling addSpendAccount for testCampaign4:testStrategy4 for SlaveBanker router2
agent testAgent5_5500 connected to router
agent testAgent5_5500 connected to router
got new agent testAgent5_5500
got configuration message testAgent5_5500
got configuration message testAgent5_5500
got configuration message testAgent5_5500
got configuration message testAgent5_5500
got configuration message testAgent5_5500
********* calling addSpendAccount for testCampaign5:testStrategy5 for SlaveBanker pal1
got configuration message testAgent5_5500
2018-10-24 15:05:58.847 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:58.848 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:58.848 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:58.848 ZMQ connecting to router2/agents
2018-10-24 15:05:58.849 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:58.849 ZMQ Trace connecting to router1 / router1
********* calling addSpendAccount for testCampaign5:testStrategy5 for SlaveBanker router2
2018-10-24 15:05:58.849 ZMQ connecting to router1/agents
agent testAgent6_5500 connected to router
2018-10-24 15:05:58.850 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:58.850 ZMQ Trace connecting to pal1 / pal1
********* calling addSpendAccount for testCampaign5:testStrategy5 for SlaveBanker router1
2018-10-24 15:05:58.850 ZMQ connecting to pal1/agents
agent testAgent6_5500 connected to router
2018-10-24 15:05:58.851 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
got new agent testAgent6_5500
got configuration message testAgent6_5500
got configuration message testAgent6_5500
got configuration message testAgent6_5500
got configuration message testAgent6_5500
got configuration message testAgent6_5500
********* calling addSpendAccount for testCampaign6:testStrategy6 for SlaveBanker pal1
got configuration message testAgent6_5500
2018-10-24 15:05:58.868 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:58.869 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:58.869 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:58.869 ZMQ connecting to router2/agents
2018-10-24 15:05:58.870 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:58.870 ZMQ Trace connecting to router1 / router1
********* calling addSpendAccount for testCampaign6:testStrategy6 for SlaveBanker router2
2018-10-24 15:05:58.870 ZMQ connecting to router1/agents
agent testAgent7_5500 connected to router
2018-10-24 15:05:58.871 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:58.871 ZMQ Trace connecting to pal1 / pal1
********* calling addSpendAccount for testCampaign6:testStrategy6 for SlaveBanker router1
2018-10-24 15:05:58.871 ZMQ connecting to pal1/agents
2018-10-24 15:05:58.871 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
got new agent testAgent7_5500
agent testAgent7_5500 connected to router
got configuration message testAgent7_5500
got configuration message testAgent7_5500
got configuration message testAgent7_5500
got configuration message testAgent7_5500
got configuration message testAgent7_5500
********* calling addSpendAccount for testCampaign7:testStrategy7 for SlaveBanker pal1
got configuration message testAgent7_5500
2018-10-24 15:05:58.889 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:58.889 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:58.890 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:58.890 ZMQ connecting to router2/agents
2018-10-24 15:05:58.890 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:58.890 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:58.890 ZMQ connecting to router1/agents
********* calling addSpendAccount for testCampaign7:testStrategy7 for SlaveBanker router2
2018-10-24 15:05:58.890 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:58.891 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:58.891 ZMQ connecting to pal1/agents
agent testAgent8_5500 connected to router
********* calling addSpendAccount for testCampaign7:testStrategy7 for SlaveBanker router1
2018-10-24 15:05:58.891 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
agent testAgent8_5500 connected to router
got new agent testAgent8_5500
got configuration message testAgent8_5500
got configuration message testAgent8_5500
got configuration message testAgent8_5500
got configuration message testAgent8_5500
got configuration message testAgent8_5500
********* calling addSpendAccount for testCampaign8:testStrategy8 for SlaveBanker pal1
got configuration message testAgent8_5500
2018-10-24 15:05:58.907 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:58.907 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:58.908 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:58.908 ZMQ connecting to router2/agents
2018-10-24 15:05:58.908 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:58.908 ZMQ Trace connecting to router1 / router1
********* calling addSpendAccount for testCampaign8:testStrategy8 for SlaveBanker router2
2018-10-24 15:05:58.909 ZMQ connecting to router1/agents
agent testAgent9_5500 connected to router
2018-10-24 15:05:58.909 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
********* calling addSpendAccount for testCampaign8:testStrategy8 for SlaveBanker router1
2018-10-24 15:05:58.910 ZMQ Trace connecting to pal1 / pal1
agent testAgent9_5500 connected to router
2018-10-24 15:05:58.910 ZMQ connecting to pal1/agents
2018-10-24 15:05:58.910 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
got new agent testAgent9_5500
got configuration message testAgent9_5500
got configuration message testAgent9_5500
got configuration message testAgent9_5500
got configuration message testAgent9_5500
got configuration message testAgent9_5500
********* calling addSpendAccount for testCampaign9:testStrategy9 for SlaveBanker pal1
got configuration message testAgent9_5500
2018-10-24 15:05:58.925 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:58.925 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:58.926 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:58.926 ZMQ connecting to router2/agents
2018-10-24 15:05:58.926 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
********* calling addSpendAccount for testCampaign9:testStrategy9 for SlaveBanker router2
2018-10-24 15:05:58.926 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:58.927 ZMQ connecting to router1/agents
agent testAgent10_5500 connected to router
2018-10-24 15:05:58.927 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:58.927 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:58.927 ZMQ connecting to pal1/agents
got new agent testAgent10_5500
********* calling addSpendAccount for testCampaign9:testStrategy9 for SlaveBanker router1
2018-10-24 15:05:58.928 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
agent testAgent10_5500 connected to router
got configuration message testAgent10_5500
got configuration message testAgent10_5500
got configuration message testAgent10_5500
********* calling addSpendAccount for testCampaign10:testStrategy10 for SlaveBanker pal1
got configuration message testAgent10_5500
got configuration message testAgent10_5500
got configuration message testAgent10_5500
2018-10-24 15:05:58.946 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:58.947 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:58.947 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:58.947 ZMQ connecting to router2/agents
got new agent testAgent11_5500
2018-10-24 15:05:58.948 ZMQ connected to tcp://rtbkit2.localdomain:16001
********* calling addSpendAccount for testCampaign10:testStrategy10 for SlaveBanker router2
agent testAgent11_5500 connected to router
BiddingAgent is connected to router router2
2018-10-24 15:05:58.948 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:58.948 ZMQ connecting to router1/agents
2018-10-24 15:05:58.949 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:58.949 ZMQ Trace connecting to pal1 / pal1
********* calling addSpendAccount for testCampaign10:testStrategy10 for SlaveBanker 2018-10-24 15:05:58.949 ZMQ connecting to pal1/agents
router1
2018-10-24 15:05:58.949 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
agent testAgent11_5500 connected to router
got configuration message testAgent11_5500
got configuration message testAgent11_5500
got configuration message testAgent11_5500
got configuration message testAgent11_5500
got configuration message testAgent11_5500
********* calling addSpendAccount for testCampaign11:testStrategy11 for SlaveBanker pal1
got configuration message testAgent11_5500
2018-10-24 15:05:58.966 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:58.967 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:58.967 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:58.967 ZMQ connecting to router2/agents
2018-10-24 15:05:58.967 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:58.967 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:58.967 ZMQ connecting to router1/agents
********* calling addSpendAccount for testCampaign11:testStrategy11 for SlaveBanker router2
agent testAgent12_5500 connected to router
got new agent testAgent12_5500
2018-10-24 15:05:58.968 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:58.968 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:58.968 ZMQ connecting to pal1/agents
2018-10-24 15:05:58.969 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign11:testStrategy11 for SlaveBanker router1
agent testAgent12_5500 connected to router
got configuration message testAgent12_5500
got configuration message testAgent12_5500
got configuration message testAgent12_5500
got configuration message testAgent12_5500
got configuration message testAgent12_5500
********* calling addSpendAccount for testCampaign12:testStrategy12 for SlaveBanker pal1
got configuration message testAgent12_5500
2018-10-24 15:05:58.988 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:58.989 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:58.989 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:58.989 ZMQ connecting to router2/agents
2018-10-24 15:05:58.989 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:58.989 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:58.989 ZMQ connecting to router1/agents
********* calling addSpendAccount for testCampaign12:testStrategy12 for SlaveBanker router2
agent testAgent13_5500 connected to router
2018-10-24 15:05:58.989 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:58.990 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:58.990 ZMQ connecting to pal1/agents
********* calling addSpendAccount for testCampaign12:testStrategy12 for SlaveBanker router1
2018-10-24 15:05:58.990 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
agent testAgent13_5500 connected to router
got new agent testAgent13_5500
got configuration message testAgent13_5500
got configuration message testAgent13_5500got configuration message testAgent13_5500
********* calling addSpendAccount for testCampaign13:testStrategy13 for SlaveBanker pal1
got configuration message testAgent13_5500

got configuration message testAgent13_5500
got configuration message testAgent13_5500
2018-10-24 15:05:59.006 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.006 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.006 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.006 ZMQ connecting to router2/agents
2018-10-24 15:05:59.006 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.006 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.006 ZMQ connecting to router1/agents
********* calling addSpendAccount for testCampaign13:testStrategy13 for SlaveBanker router2
2018-10-24 15:05:59.007 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.007 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.007 ZMQ connecting to pal1/agents
********* calling addSpendAccount for testCampaign13:testStrategy13 for SlaveBanker router1
2018-10-24 15:05:59.007 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
agent testAgent14_5500 connected to router
agent testAgent14_5500 connected to router
got new agent testAgent14_5500
got configuration message testAgent14_5500
got configuration message testAgent14_5500
got configuration message testAgent14_5500
got configuration message testAgent14_5500
got configuration message testAgent14_5500
********* calling addSpendAccount for testCampaign14:testStrategy14 for SlaveBanker pal1
got configuration message testAgent14_5500
2018-10-24 15:05:59.020 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.020 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.021 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.021 ZMQ connecting to router2/agents
2018-10-24 15:05:59.021 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.021 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.021 ZMQ connecting to router1/agents
2018-10-24 15:05:59.021 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
********* calling addSpendAccount for testCampaign14:testStrategy14 for SlaveBanker router2
2018-10-24 15:05:59.021 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.021 ZMQ connecting to pal1/agents
2018-10-24 15:05:59.022 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign14:testStrategy14 for SlaveBanker router1
agent testAgent15_5500 connected to router
agent testAgent15_5500 connected to router
got new agent testAgent15_5500
got configuration message testAgent15_5500
got configuration message testAgent15_5500
got configuration message testAgent15_5500
got configuration message testAgent15_5500
got configuration message testAgent15_5500
********* calling addSpendAccount for testCampaign15:testStrategy15 for SlaveBanker pal1
got configuration message testAgent15_5500
2018-10-24 15:05:59.036 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.036 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.036 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.037 ZMQ connecting to router2/agents
2018-10-24 15:05:59.037 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.037 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.037 ZMQ connecting to router1/agents
2018-10-24 15:05:59.037 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.037 ZMQ Trace connecting to pal1 / pal1
********* calling addSpendAccount for testCampaign15:testStrategy15 for SlaveBanker router2
2018-10-24 15:05:59.037 ZMQ connecting to pal1/agents
********* calling addSpendAccount for testCampaign15:testStrategy15 for SlaveBanker router1
2018-10-24 15:05:59.038 ZMQ connected to tcp://rtbkit2.localdomain:15800
agent testAgent16_5500 connected to router
BiddingAgent is connected to post auction service pal1
agent testAgent16_5500 connected to router
got new agent testAgent16_5500
got configuration message testAgent16_5500
got configuration message testAgent16_5500
got configuration message testAgent16_5500
got configuration message testAgent16_5500
got configuration message testAgent16_5500
********* calling addSpendAccount for testCampaign16:testStrategy16 for SlaveBanker pal1
got configuration message testAgent16_5500
2018-10-24 15:05:59.051 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.051 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.051 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.051 ZMQ connecting to router2/agents
2018-10-24 15:05:59.051 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.051 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.052 ZMQ connecting to router1/agents
********* calling addSpendAccount for testCampaign16:testStrategy16 for SlaveBanker router2
2018-10-24 15:05:59.052 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.052 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.052 ZMQ connecting to pal1/agents
agent testAgent17_5500 connected to router
2018-10-24 15:05:59.052 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign16:testStrategy16 for SlaveBanker router1
agent testAgent17_5500 connected to router
got new agent testAgent17_5500
got configuration message testAgent17_5500
got configuration message testAgent17_5500
got configuration message testAgent17_5500
got configuration message testAgent17_5500
got configuration message testAgent17_5500
********* calling addSpendAccount for testCampaign17:testStrategy17 for SlaveBanker pal1
got configuration message testAgent17_5500
********* calling addSpendAccount for testCampaign17:testStrategy17 for SlaveBanker router2
********* calling addSpendAccount for testCampaign17:testStrategy17 for SlaveBanker router1
2018-10-24 15:05:59.407 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.408 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.408 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.408 ZMQ connecting to router2/agents
2018-10-24 15:05:59.409 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.409 ZMQ Trace connecting to router1 / router1
agent testAgent18_5500 connected to router
2018-10-24 15:05:59.409 ZMQ connecting to router1/agents
2018-10-24 15:05:59.409 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.409 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.409 ZMQ connecting to pal1/agents
2018-10-24 15:05:59.409 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
agent testAgent18_5500 connected to router
got new agent testAgent18_5500
got configuration message testAgent18_5500
got configuration message testAgent18_5500
got configuration message testAgent18_5500
got configuration message testAgent18_5500
got configuration message testAgent18_5500
********* calling addSpendAccount for testCampaign18:testStrategy18 for SlaveBanker pal1
got configuration message testAgent18_5500
2018-10-24 15:05:59.432 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.432 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.432 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.432 ZMQ connecting to router2/agents
2018-10-24 15:05:59.432 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.432 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.432 ZMQ connecting to router1/agents
2018-10-24 15:05:59.432 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.432 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.432 ZMQ connecting to pal1/agents
2018-10-24 15:05:59.432 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign18:testStrategy18 for SlaveBanker router2
********* calling addSpendAccount for testCampaign18:testStrategy18 for SlaveBanker router1
agent testAgent19_5500 connected to router
agent testAgent19_5500 connected to router
got new agent testAgent19_5500
got configuration message testAgent19_5500
got configuration message testAgent19_5500
got configuration message testAgent19_5500
got configuration message testAgent19_5500
got configuration message testAgent19_5500
********* calling addSpendAccount for testCampaign19:testStrategy19 for SlaveBanker pal1
got configuration message testAgent19_5500
2018-10-24 15:05:59.445 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.446 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.446 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.446 ZMQ connecting to router2/agents
2018-10-24 15:05:59.446 ZMQ connected to tcp://rtbkit2.localdomain:16001
********* calling addSpendAccount for testCampaign19:testStrategy19 for SlaveBanker router2
agent testAgent20_5500 connected to router
BiddingAgent is connected to router router2
2018-10-24 15:05:59.447 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.447 ZMQ connecting to router1/agents
2018-10-24 15:05:59.448 ZMQ connected to tcp://rtbkit2.localdomain:16000
********* calling addSpendAccount for testCampaign19:testStrategy19 for SlaveBanker router1
agent testAgent20_5500 connected to router
BiddingAgent is connected to router router1
2018-10-24 15:05:59.448 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.448 ZMQ connecting to pal1/agents
2018-10-24 15:05:59.449 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
got new agent testAgent20_5500
got configuration message testAgent20_5500
got configuration message testAgent20_5500
got configuration message testAgent20_5500
got configuration message testAgent20_5500
got configuration message testAgent20_5500
********* calling addSpendAccount for testCampaign20:testStrategy20 for SlaveBanker pal1
got configuration message testAgent20_5500
2018-10-24 15:05:59.462 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.462 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.462 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.463 ZMQ connecting to router2/agents
2018-10-24 15:05:59.463 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.463 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.463 ZMQ connecting to router1/agents
********* calling addSpendAccount for testCampaign20:testStrategy20 for SlaveBanker router2
agent testAgent21_5500 connected to router
2018-10-24 15:05:59.464 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.464 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.464 ZMQ connecting to pal1/agents
********* calling addSpendAccount for testCampaign20:testStrategy20 for SlaveBanker router1
agent testAgent21_5500 connected to router
2018-10-24 15:05:59.465 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
got new agent testAgent21_5500
got configuration message testAgent21_5500
got configuration message testAgent21_5500
got configuration message testAgent21_5500
got configuration message testAgent21_5500
got configuration message testAgent21_5500
********* calling addSpendAccount for testCampaign21:testStrategy21 for SlaveBanker pal1
got configuration message testAgent21_5500
2018-10-24 15:05:59.477 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.477 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.477 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.477 ZMQ connecting to router2/agents
2018-10-24 15:05:59.477 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.477 ZMQ Trace connecting to router1 / router1
********* calling addSpendAccount for testCampaign21:testStrategy21 for SlaveBanker router2
agent testAgent22_5500 connected to router
2018-10-24 15:05:59.477 ZMQ connecting to router1/agents
2018-10-24 15:05:59.478 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.478 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.478 ZMQ connecting to pal1/agents
********* calling addSpendAccount for testCampaign21:testStrategy21 for SlaveBanker router1
agent testAgent22_5500 connected to router
2018-10-24 15:05:59.479 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
got new agent testAgent22_5500
got configuration message testAgent22_5500
got configuration message testAgent22_5500
got configuration message testAgent22_5500
got configuration message testAgent22_5500
got configuration message testAgent22_5500
********* calling addSpendAccount for testCampaign22:testStrategy22 for SlaveBanker pal1
got configuration message testAgent22_5500
2018-10-24 15:05:59.491 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.491 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.491 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.491 ZMQ connecting to router2/agents
2018-10-24 15:05:59.491 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.491 ZMQ Trace connecting to router1 / router1
********* calling addSpendAccount for testCampaign22:testStrategy22 for SlaveBanker router2
agent testAgent23_5500 connected to router
2018-10-24 15:05:59.492 ZMQ connecting to router1/agents
2018-10-24 15:05:59.492 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.492 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.492 ZMQ connecting to pal1/agents
2018-10-24 15:05:59.493 ZMQ connected to tcp://rtbkit2.localdomain:15800
********* calling addSpendAccount for testCampaign22:testStrategy22 for SlaveBanker router1
agent testAgent23_5500 connected to router
BiddingAgent is connected to post auction service pal1
got new agent testAgent23_5500
got configuration message testAgent23_5500
got configuration message testAgent23_5500
got configuration message testAgent23_5500
got configuration message testAgent23_5500
got configuration message testAgent23_5500
********* calling addSpendAccount for testCampaign23:testStrategy23 for SlaveBanker pal1
got configuration message testAgent23_5500
2018-10-24 15:05:59.508 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.508 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.508 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.508 ZMQ connecting to router2/agents
2018-10-24 15:05:59.508 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.508 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.509 ZMQ connecting to router1/agents
2018-10-24 15:05:59.509 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.509 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.509 ZMQ connecting to pal1/agents
2018-10-24 15:05:59.509 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign23:testStrategy23 for SlaveBanker router2
agent testAgent24_5500 connected to router
********* calling addSpendAccount for testCampaign23:testStrategy23 for SlaveBanker router1
agent testAgent24_5500 connected to router
got new agent testAgent24_5500
got configuration message testAgent24_5500
got configuration message testAgent24_5500
got configuration message testAgent24_5500
got configuration message testAgent24_5500
got configuration message testAgent24_5500
********* calling addSpendAccount for testCampaign24:testStrategy24 for SlaveBanker pal1
got configuration message testAgent24_5500
2018-10-24 15:05:59.522 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.523 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.523 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.523 ZMQ connecting to router2/agents
2018-10-24 15:05:59.523 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.523 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.523 ZMQ connecting to router1/agents
2018-10-24 15:05:59.523 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.523 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.523 ZMQ connecting to pal1/agents
2018-10-24 15:05:59.524 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign24:testStrategy24 for SlaveBanker router2
agent testAgent25_5500 connected to router
********* calling addSpendAccount for testCampaign24:testStrategy24 for SlaveBanker router1
agent testAgent25_5500 connected to router
got new agent testAgent25_5500
got configuration message testAgent25_5500
got configuration message testAgent25_5500
got configuration message testAgent25_5500
got configuration message testAgent25_5500
got configuration message testAgent25_5500
********* calling addSpendAccount for testCampaign25:testStrategy25 for SlaveBanker pal1
got configuration message testAgent25_5500
2018-10-24 15:05:59.538 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.538 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.539 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.539 ZMQ connecting to router2/agents
2018-10-24 15:05:59.539 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.539 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.539 ZMQ connecting to router1/agents
2018-10-24 15:05:59.539 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.539 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.539 ZMQ connecting to pal1/agents
2018-10-24 15:05:59.539 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign25:testStrategy25 for SlaveBanker router2
agent testAgent26_5500 connected to router
********* calling addSpendAccount for testCampaign25:testStrategy25 for SlaveBanker router1
agent testAgent26_5500 connected to router
got new agent testAgent26_5500
got configuration message testAgent26_5500
got configuration message testAgent26_5500
got configuration message testAgent26_5500
got configuration message testAgent26_5500
got configuration message testAgent26_5500
********* calling addSpendAccount for testCampaign26:testStrategy26 for SlaveBanker pal1
got configuration message testAgent26_5500
2018-10-24 15:05:59.554 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.554 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.554 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.554 ZMQ connecting to router2/agents
2018-10-24 15:05:59.554 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.554 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.554 ZMQ connecting to router1/agents
2018-10-24 15:05:59.555 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.555 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.555 ZMQ connecting to pal1/agents
2018-10-24 15:05:59.555 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign26:testStrategy26 for SlaveBanker router2
agent testAgent27_5500 connected to router
********* calling addSpendAccount for testCampaign26:testStrategy26 for SlaveBanker router1
agent testAgent27_5500 connected to router
got new agent testAgent27_5500
got configuration message testAgent27_5500
got configuration message testAgent27_5500
got configuration message testAgent27_5500
********* calling addSpendAccount for testCampaign27:testStrategy27 for SlaveBanker pal1
got configuration message testAgent27_5500
got configuration message testAgent27_5500
got configuration message testAgent27_5500
2018-10-24 15:05:59.576 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.576 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.577 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.577 ZMQ connecting to router2/agents
2018-10-24 15:05:59.577 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.577 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.577 ZMQ connecting to router1/agents
********* calling addSpendAccount for testCampaign27:testStrategy27 for SlaveBanker router2
got new agent testAgent28_5500
agent testAgent28_5500 connected to router
2018-10-24 15:05:59.578 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.578 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.578 ZMQ connecting to pal1/agents
2018-10-24 15:05:59.579 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign27:testStrategy27 for SlaveBanker router1
agent testAgent28_5500 connected to router
got configuration message testAgent28_5500
got configuration message testAgent28_5500
got configuration message testAgent28_5500
got configuration message testAgent28_5500
got configuration message testAgent28_5500
********* calling addSpendAccount for testCampaign28:testStrategy28 for SlaveBanker pal1
got configuration message testAgent28_5500
2018-10-24 15:05:59.595 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.595 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.595 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.595 ZMQ connecting to router2/agents
2018-10-24 15:05:59.596 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.596 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.596 ZMQ connecting to router1/agents
2018-10-24 15:05:59.596 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.596 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.596 ZMQ connecting to pal1/agents
2018-10-24 15:05:59.596 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign28:testStrategy28 for SlaveBanker router2
agent testAgent29_5500 connected to router
********* calling addSpendAccount for testCampaign28:testStrategy28 for SlaveBanker router1
agent testAgent29_5500 connected to router
got new agent testAgent29_5500
got configuration message testAgent29_5500
got configuration message testAgent29_5500
got configuration message testAgent29_5500
got configuration message testAgent29_5500
got configuration message testAgent29_5500
********* calling addSpendAccount for testCampaign29:testStrategy29 for SlaveBanker pal1
got configuration message testAgent29_5500
2018-10-24 15:05:59.615 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.615 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.616 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.616 ZMQ connecting to router2/agents
2018-10-24 15:05:59.616 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.616 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.616 ZMQ connecting to router1/agents
2018-10-24 15:05:59.616 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.616 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.616 ZMQ connecting to pal1/agents
2018-10-24 15:05:59.616 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign29:testStrategy29 for SlaveBanker router2
agent testAgent30_5500 connected to router
********* calling addSpendAccount for testCampaign29:testStrategy29 for SlaveBanker router1
got new agent testAgent30_5500
agent testAgent30_5500 connected to router
got configuration message testAgent30_5500
got configuration message testAgent30_5500
got configuration message testAgent30_5500
got configuration message testAgent30_5500
got configuration message testAgent30_5500
********* calling addSpendAccount for testCampaign30:testStrategy30 for SlaveBanker pal1
got configuration message testAgent30_5500
2018-10-24 15:05:59.635 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.635 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.635 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.635 ZMQ connecting to router2/agents
2018-10-24 15:05:59.636 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.636 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.636 ZMQ connecting to router1/agents
2018-10-24 15:05:59.636 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.636 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.636 ZMQ connecting to pal1/agents
2018-10-24 15:05:59.636 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign30:testStrategy30 for SlaveBanker router2
agent testAgent31_5500 connected to router
********* calling addSpendAccount for testCampaign30:testStrategy30 for SlaveBanker router1
agent testAgent31_5500 connected to router
got new agent testAgent31_5500
got configuration message testAgent31_5500
got configuration message testAgent31_5500
got configuration message testAgent31_5500
********* calling addSpendAccount for testCampaign31:testStrategy31 for SlaveBanker pal1
got configuration message testAgent31_5500
got configuration message testAgent31_5500
got configuration message testAgent31_5500
2018-10-24 15:05:59.655 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.655 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.655 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.655 ZMQ connecting to router2/agents
2018-10-24 15:05:59.655 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.655 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.655 ZMQ connecting to router1/agents
2018-10-24 15:05:59.655 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.655 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.655 ZMQ connecting to pal1/agents
2018-10-24 15:05:59.655 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign31:testStrategy31 for SlaveBanker router2
agent testAgent32_5500 connected to router
********* calling addSpendAccount for testCampaign31:testStrategy31 for SlaveBanker router1
agent testAgent32_5500 connected to router
got new agent testAgent32_5500
got configuration message testAgent32_5500
got configuration message testAgent32_5500
got configuration message testAgent32_5500
********* calling addSpendAccount for testCampaign32:testStrategy32 for SlaveBanker pal1
got configuration message testAgent32_5500
got configuration message testAgent32_5500
got configuration message testAgent32_5500
2018-10-24 15:05:59.667 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.668 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.668 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.668 ZMQ connecting to router2/agents
2018-10-24 15:05:59.668 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.668 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.668 ZMQ connecting to router1/agents
********* calling addSpendAccount for testCampaign32:testStrategy32 for SlaveBanker router2
got new agent testAgent33_5500
agent testAgent33_5500 connected to router
2018-10-24 15:05:59.669 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.669 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.669 ZMQ connecting to pal1/agents
********* calling addSpendAccount for testCampaign32:testStrategy32 for SlaveBanker router1
agent testAgent33_5500 connected to router
2018-10-24 15:05:59.670 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
got configuration message testAgent33_5500
got configuration message testAgent33_5500
got configuration message testAgent33_5500
got configuration message testAgent33_5500
got configuration message testAgent33_5500
********* calling addSpendAccount for testCampaign33:testStrategy33 for SlaveBanker pal1
got configuration message testAgent33_5500
2018-10-24 15:05:59.691 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.691 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.691 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.691 ZMQ connecting to router2/agents
2018-10-24 15:05:59.691 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.691 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.692 ZMQ connecting to router1/agents
2018-10-24 15:05:59.692 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.692 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.692 ZMQ connecting to pal1/agents
2018-10-24 15:05:59.692 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign33:testStrategy33 for SlaveBanker router2
agent testAgent34_5500 connected to router
********* calling addSpendAccount for testCampaign33:testStrategy33 for SlaveBanker router1
agent testAgent34_5500 connected to router
got new agent testAgent34_5500
got configuration message testAgent34_5500
got configuration message testAgent34_5500
got configuration message testAgent34_5500
got configuration message testAgent34_5500
got configuration message testAgent34_5500
********* calling addSpendAccount for testCampaign34:testStrategy34 for SlaveBanker pal1
got configuration message testAgent34_5500
2018-10-24 15:05:59.710 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.710 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.710 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.710 ZMQ connecting to router2/agents
2018-10-24 15:05:59.710 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.710 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.710 ZMQ connecting to router1/agents
2018-10-24 15:05:59.710 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.710 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.711 ZMQ connecting to pal1/agents
********* calling addSpendAccount for testCampaign34:testStrategy34 for SlaveBanker router2
2018-10-24 15:05:59.711 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
agent testAgent35_5500 connected to router
********* calling addSpendAccount for testCampaign34:testStrategy34 for SlaveBanker router1
agent testAgent35_5500 connected to router
got new agent testAgent35_5500
got configuration message testAgent35_5500
got configuration message testAgent35_5500
got configuration message testAgent35_5500
********* calling addSpendAccount for testCampaign35:testStrategy35 for SlaveBanker pal1
got configuration message testAgent35_5500
got configuration message testAgent35_5500
got configuration message testAgent35_5500
2018-10-24 15:05:59.743 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.743 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.743 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.743 ZMQ connecting to router2/agents
2018-10-24 15:05:59.744 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.744 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.744 ZMQ connecting to router1/agents
2018-10-24 15:05:59.744 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.744 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.744 ZMQ connecting to pal1/agents
********* calling addSpendAccount for testCampaign35:testStrategy35 for SlaveBanker router2
got new agent testAgent36_5500
2018-10-24 15:05:59.745 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
agent testAgent36_5500 connected to router
********* calling addSpendAccount for testCampaign35:testStrategy35 for SlaveBanker router1
got configuration message testAgent36_5500
got configuration message testAgent36_5500
got configuration message testAgent36_5500
got configuration message testAgent36_5500got configuration message testAgent36_5500

********* calling addSpendAccount for testCampaign36:testStrategy36 for SlaveBanker pal1
got configuration message testAgent36_5500
********* calling addSpendAccount for testCampaign36:testStrategy36 for SlaveBanker router1
agent testAgent36_5500 connected to router
********* calling addSpendAccount for testCampaign36:testStrategy36 for SlaveBanker router2
2018-10-24 15:05:59.775 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.776 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.776 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.776 ZMQ connecting to router2/agents
2018-10-24 15:05:59.776 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
agent testAgent37_5500 connected to router
2018-10-24 15:05:59.776 ZMQ Trace connecting to router1 / router1
2018-10-24 15:05:59.776 ZMQ connecting to router1/agents
2018-10-24 15:05:59.777 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.777 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:05:59.777 ZMQ connecting to pal1/agents
agent testAgent37_5500 connected to router
2018-10-24 15:05:59.777 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
got new agent testAgent37_5500
got configuration message testAgent37_5500
got configuration message testAgent37_5500
got configuration message testAgent37_5500
********* calling addSpendAccount for testCampaign37:testStrategy37 for SlaveBanker pal1
got configuration message testAgent37_5500
got configuration message testAgent37_5500
got configuration message testAgent37_5500
********* calling addSpendAccount for testCampaign37:testStrategy37 for SlaveBanker router2
********* calling addSpendAccount for testCampaign37:testStrategy37 for SlaveBanker router1
2018-10-24 15:05:59.799 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:05:59.799 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:05:59.799 ZMQ Trace connecting to router2 / router2
2018-10-24 15:05:59.799 ZMQ connecting to router2/agents
2018-10-24 15:05:59.799 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:05:59.800 ZMQ Trace connecting to router1 / router1
agent testAgent38_5500 connected to router
2018-10-24 15:05:59.800 ZMQ connecting to router1/agents
got new agent testAgent38_5500
2018-10-24 15:05:59.800 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:05:59.800 ZMQ Trace connecting to pal1 / pal1
agent testAgent38_5500 connected to router
2018-10-24 15:05:59.801 ZMQ connecting to pal1/agents
2018-10-24 15:05:59.801 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
got configuration message testAgent38_5500
got configuration message testAgent38_5500
got configuration message testAgent38_5500
********* calling addSpendAccount for testCampaign38:testStrategy38 for SlaveBanker pal1
got configuration message testAgent38_5500
got configuration message testAgent38_5500
got configuration message testAgent38_5500
********* calling addSpendAccount for testCampaign38:testStrategy38 for SlaveBanker router2
********* calling addSpendAccount for testCampaign38:testStrategy38 for SlaveBanker router1
2018-10-24 15:06:00.168 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:06:00.169 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:06:00.169 ZMQ Trace connecting to router2 / router2
2018-10-24 15:06:00.169 ZMQ connecting to router2/agents
2018-10-24 15:06:00.169 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:06:00.169 ZMQ Trace connecting to router1 / router1
2018-10-24 15:06:00.169 ZMQ connecting to router1/agents
2018-10-24 15:06:00.169 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:06:00.169 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:06:00.169 ZMQ connecting to pal1/agents
2018-10-24 15:06:00.169 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
agent testAgent39_5500 connected to router
agent testAgent39_5500 connected to router
got new agent testAgent39_5500
got configuration message testAgent39_5500
got configuration message testAgent39_5500
got configuration message testAgent39_5500
got configuration message testAgent39_5500
got configuration message testAgent39_5500
********* calling addSpendAccount for testCampaign39:testStrategy39 for SlaveBanker pal1
got configuration message testAgent39_5500
2018-10-24 15:06:00.186 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:06:00.186 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:06:00.187 ZMQ Trace connecting to router2 / router2
2018-10-24 15:06:00.187 ZMQ connecting to router2/agents
2018-10-24 15:06:00.187 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:06:00.187 ZMQ Trace connecting to router1 / router1
2018-10-24 15:06:00.187 ZMQ connecting to router1/agents
2018-10-24 15:06:00.187 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:06:00.187 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:06:00.187 ZMQ connecting to pal1/agents
2018-10-24 15:06:00.187 ZMQ connected to tcp://rtbkit2.localdomain:15800
********* calling addSpendAccount for BiddingAgent is connected to post auction service pal1
testCampaign39:testStrategy39 for SlaveBanker router2
agent testAgent40_5500 connected to router
********* calling addSpendAccount for testCampaign39:testStrategy39 for SlaveBanker router1
agent testAgent40_5500 connected to router
got new agent testAgent40_5500
got configuration message testAgent40_5500
got configuration message testAgent40_5500got configuration message testAgent40_5500
got configuration message testAgent40_5500
got configuration message testAgent40_5500

********* calling addSpendAccount for testCampaign40:testStrategy40 for SlaveBanker pal1
got configuration message testAgent40_5500
2018-10-24 15:06:00.200 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:06:00.201 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:06:00.201 ZMQ Trace connecting to router2 / router2
2018-10-24 15:06:00.201 ZMQ connecting to router2/agents
2018-10-24 15:06:00.201 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:06:00.201 ZMQ Trace connecting to router1 / router1
2018-10-24 15:06:00.201 ZMQ connecting to router1/agents
got new agent testAgent41_5500
2018-10-24 15:06:00.201 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:06:00.201 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:06:00.201 ZMQ connecting to pal1/agents
********* calling addSpendAccount for testCampaign40:testStrategy40 for SlaveBanker router2
2018-10-24 15:06:00.202 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
agent testAgent41_5500 connected to router
********* calling addSpendAccount for testCampaign40:testStrategy40 for SlaveBanker router1
agent testAgent41_5500 connected to router
got configuration message testAgent41_5500
got configuration message testAgent41_5500
got configuration message testAgent41_5500
got configuration message testAgent41_5500
********* calling addSpendAccount for testCampaign41:testStrategy41 for SlaveBanker pal1
got configuration message testAgent41_5500
got configuration message testAgent41_5500
2018-10-24 15:06:00.216 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:06:00.217 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:06:00.217 ZMQ Trace connecting to router2 / router2
2018-10-24 15:06:00.217 ZMQ connecting to router2/agents
2018-10-24 15:06:00.217 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:06:00.217 ZMQ Trace connecting to router1 / router1
2018-10-24 15:06:00.217 ZMQ connecting to router1/agents
2018-10-24 15:06:00.217 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:06:00.217 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:06:00.217 ZMQ connecting to pal1/agents
2018-10-24 15:06:00.217 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign41:testStrategy41 for SlaveBanker router2
********* calling addSpendAccount for testCampaign41:testStrategy41 for SlaveBanker router1
agent testAgent42_5500 connected to router
agent testAgent42_5500 connected to router
got new agent testAgent42_5500
got configuration message testAgent42_5500
got configuration message testAgent42_5500
got configuration message testAgent42_5500
got configuration message testAgent42_5500
got configuration message testAgent42_5500
********* calling addSpendAccount for testCampaign42:testStrategy42 for SlaveBanker pal1
got configuration message testAgent42_5500
2018-10-24 15:06:00.231 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:06:00.231 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:06:00.231 ZMQ Trace connecting to router2 / router2
2018-10-24 15:06:00.231 ZMQ connecting to router2/agents
2018-10-24 15:06:00.231 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:06:00.231 ZMQ Trace connecting to router1 / router1
2018-10-24 15:06:00.231 ZMQ connecting to router1/agents
2018-10-24 15:06:00.232 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:06:00.232 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:06:00.232 ZMQ connecting to pal1/agents
2018-10-24 15:06:00.232 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign42:testStrategy42 for SlaveBanker router2
agent testAgent43_5500 connected to router
********* calling addSpendAccount for testCampaign42:testStrategy42 for SlaveBanker router1
agent testAgent43_5500 connected to router
got new agent testAgent43_5500
got configuration message testAgent43_5500
got configuration message testAgent43_5500
got configuration message testAgent43_5500
got configuration message testAgent43_5500
got configuration message testAgent43_5500
********* calling addSpendAccount for testCampaign43:testStrategy43 for SlaveBanker pal1
got configuration message testAgent43_5500
2018-10-24 15:06:00.246 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:06:00.247 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:06:00.247 ZMQ Trace connecting to router2 / router2
2018-10-24 15:06:00.247 ZMQ connecting to router2/agents
2018-10-24 15:06:00.247 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:06:00.247 ZMQ Trace connecting to router1 / router1
2018-10-24 15:06:00.248 ZMQ connecting to router1/agents
********* calling addSpendAccount for testCampaign43:testStrategy43 for SlaveBanker router2
2018-10-24 15:06:00.248 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:06:00.248 ZMQ Trace connecting to pal1 / pal1
agent testAgent44_5500 connected to router
2018-10-24 15:06:00.248 ZMQ connecting to pal1/agents
********* calling addSpendAccount for testCampaign43:testStrategy43 for SlaveBanker router1
2018-10-24 15:06:00.248 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
agent testAgent44_5500 connected to router
got new agent testAgent44_5500
got configuration message testAgent44_5500
got configuration message testAgent44_5500
got configuration message testAgent44_5500
got configuration message testAgent44_5500
got configuration message testAgent44_5500
********* calling addSpendAccount for testCampaign44:testStrategy44 for SlaveBanker pal1
got configuration message testAgent44_5500
2018-10-24 15:06:00.265 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:06:00.265 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:06:00.265 ZMQ Trace connecting to router2 / router2
2018-10-24 15:06:00.266 ZMQ connecting to router2/agents
2018-10-24 15:06:00.266 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:06:00.266 ZMQ Trace connecting to router1 / router1
2018-10-24 15:06:00.266 ZMQ connecting to router1/agents
2018-10-24 15:06:00.266 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:06:00.266 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:06:00.266 ZMQ connecting to pal1/agents
2018-10-24 15:06:00.267 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign44:testStrategy44 for SlaveBanker router1
got new agent testAgent45_5500
agent testAgent45_5500 connected to router
got configuration message testAgent45_5500
got configuration message testAgent45_5500
got configuration message testAgent45_5500
got configuration message testAgent45_5500
got configuration message testAgent45_5500
********* calling addSpendAccount for testCampaign44:testStrategy44 for SlaveBanker ********* calling addSpendAccount for testCampaign45:testStrategy45 for SlaveBanker pal1
got configuration message testAgent45_5500
router2
********* calling addSpendAccount for testCampaign45:testStrategy45 for SlaveBanker router2
agent testAgent45_5500 connected to router
2018-10-24 15:06:00.284 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:06:00.284 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:06:00.284 ZMQ Trace connecting to router2 / router2
2018-10-24 15:06:00.285 ZMQ connecting to router2/agents
2018-10-24 15:06:00.285 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:06:00.285 ZMQ Trace connecting to router1 / router1
2018-10-24 15:06:00.285 ZMQ connecting to router1/agents
agent testAgent46_5500 connected to router
2018-10-24 15:06:00.285 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:06:00.285 ZMQ Trace connecting to pal1 / pal1
2018-10-24 15:06:00.285 ZMQ connecting to pal1/agents
2018-10-24 15:06:00.286 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
********* calling addSpendAccount for testCampaign45:testStrategy45 for SlaveBanker router1
agent testAgent46_5500 connected to router
got new agent testAgent46_5500
got configuration message testAgent46_5500
got configuration message testAgent46_5500
got configuration message testAgent46_5500
got configuration message testAgent46_5500
got configuration message testAgent46_5500
********* calling addSpendAccount for testCampaign46:testStrategy46 for SlaveBanker pal1
got configuration message testAgent46_5500
2018-10-24 15:06:00.304 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:06:00.304 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:06:00.304 ZMQ Trace connecting to router2 / router2
2018-10-24 15:06:00.304 ZMQ connecting to router2/agents
2018-10-24 15:06:00.305 ZMQ connected to tcp://rtbkit2.localdomain:16001
********* calling addSpendAccount for testCampaign46:testStrategy46 for SlaveBanker router2
agent testAgent47_5500 connected to router
BiddingAgent is connected to router router2
2018-10-24 15:06:00.306 ZMQ Trace connecting to router1 / router1
2018-10-24 15:06:00.306 ZMQ connecting to router1/agents
2018-10-24 15:06:00.306 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:06:00.307 ZMQ Trace connecting to pal1 / pal1
********* calling addSpendAccount for testCampaign46:testStrategy46 for SlaveBanker router1
2018-10-24 15:06:00.307 ZMQ connecting to pal1/agents
2018-10-24 15:06:00.307 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
agent testAgent47_5500 connected to router
got new agent testAgent47_5500
got configuration message testAgent47_5500
got configuration message testAgent47_5500
got configuration message testAgent47_5500
got configuration message testAgent47_5500
got configuration message testAgent47_5500
********* calling addSpendAccount for testCampaign47:testStrategy47 for SlaveBanker pal1
got configuration message testAgent47_5500
2018-10-24 15:06:00.322 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:06:00.323 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:06:00.323 ZMQ Trace connecting to router2 / router2
got new agent testAgent48_5500
2018-10-24 15:06:00.323 ZMQ connecting to router2/agents
2018-10-24 15:06:00.324 ZMQ connected to tcp://rtbkit2.localdomain:16001
********* calling addSpendAccount for testCampaign47:testStrategy47 for SlaveBanker router2
agent testAgent48_5500 connected to router
BiddingAgent is connected to router router2
2018-10-24 15:06:00.325 ZMQ Trace connecting to router1 / router1
2018-10-24 15:06:00.325 ZMQ connecting to router1/agents
2018-10-24 15:06:00.325 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
2018-10-24 15:06:00.326 ZMQ Trace connecting to pal1 / pal1
********* calling addSpendAccount for testCampaign47:testStrategy47 for SlaveBanker router1
2018-10-24 15:06:00.326 ZMQ connecting to pal1/agents
agent testAgent48_5500 connected to router
2018-10-24 15:06:00.326 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
got configuration message testAgent48_5500
got configuration message testAgent48_5500
got configuration message testAgent48_5500
got configuration message testAgent48_5500
got configuration message testAgent48_5500********* calling addSpendAccount for testCampaign48:testStrategy48 for SlaveBanker pal1

got configuration message testAgent48_5500
2018-10-24 15:06:00.342 ZMQ connecting to agentConfigurationService/agents
2018-10-24 15:06:00.343 ZMQ connected to tcp://rtbkit2.localdomain:15001
2018-10-24 15:06:00.343 ZMQ Trace connecting to router2 / router2
2018-10-24 15:06:00.343 ZMQ connecting to router2/agents
2018-10-24 15:06:00.343 ZMQ connected to tcp://rtbkit2.localdomain:16001
BiddingAgent is connected to router router2
2018-10-24 15:06:00.343 ZMQ Trace connecting to router1 / router1
2018-10-24 15:06:00.343 ZMQ connecting to router1/agents
2018-10-24 15:06:00.343 ZMQ connected to tcp://rtbkit2.localdomain:16000
BiddingAgent is connected to router router1
********* calling addSpendAccount for testCampaign48:testStrategy48 for SlaveBanker router2
********* calling addSpendAccount for testCampaign48:testStrategy48 for SlaveBanker router1
agent testAgent49_5500 connected to router
got new agent testAgent49_5500
agent testAgent49_55002018-10-24 15:06:00.344 ZMQ Trace connecting to pal1 / pal1
 connected to router
2018-10-24 15:06:00.344 ZMQ connecting to pal1/agents
2018-10-24 15:06:00.344 ZMQ connected to tcp://rtbkit2.localdomain:15800
BiddingAgent is connected to post auction service pal1
got configuration message testAgent49_5500
got configuration message testAgent49_5500
got configuration message testAgent49_5500
got configuration message testAgent49_5500
got configuration message testAgent49_5500
********* calling addSpendAccount for testCampaign49:testStrategy49 for SlaveBanker pal1
got configuration message testAgent49_5500
2018-10-24 15:06:00.351 ZMQ Trace connecting to router2.augmentationLoop / router2.augmentationLoop
2018-10-24 15:06:00.352 ZMQ connecting to router2.augmentationLoop/augmentors
2018-10-24 15:06:00.352 ZMQ connected to tcp://rtbkit2.localdomain:15901
2018-10-24 15:06:00.352 ZMQ Trace connecting to router1.augmentationLoop / router1.augmentationLoop
2018-10-24 15:06:00.352 ZMQ connecting to router1.augmentationLoop/augmentors
2018-10-24 15:06:00.352 ZMQ connected to tcp://rtbkit2.localdomain:15900
2018-10-24 15:06:00.352 ZMQ connecting to agentConfigurationService/listen
2018-10-24 15:06:00.352 ZMQ connected to tcp://rtbkit2.localdomain:15400
augmentor fca1 has connected
2018-10-24 15:06:00.352 ZMQ Trace connecting to router2.augmentationLoop / router2.augmentationLoop
2018-10-24 15:06:00.353 ZMQ connecting to router2.augmentationLoop/augmentors
2018-10-24 15:06:00.353 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources FrequencyCapAugmentor::palEvents
2018-10-24 15:06:00.353 ZMQ connected to tcp://rtbkit2.localdomain:15901
2018-10-24 15:06:00.353 ZMQ Trace connecting to router1.augmentationLoop / router1.augmentationLoop
2018-10-24 15:06:00.353 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources 
augmentor fca1 has connected
2018-10-24 15:06:00.353 ZMQ connecting to router1.augmentationLoop/augmentors
2018-10-24 15:06:00.353 ZMQ connected to tcp://rtbkit2.localdomain:15900
2018-10-24 15:06:00.353 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources 
2018-10-24 15:06:00.353 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources ZmqNamedSocket::socket
warning: could not connect to pal1/logger immediately
2018-10-24 15:06:00.353 ZMQ connecting to agentConfigurationService/listen
2018-10-24 15:06:00.353 ZMQ connected to tcp://rtbkit2.localdomain:15400
augmentor fca2 has connected
2018-10-24 15:06:00.354 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources FrequencyCapAugmentor::palEvents
2018-10-24 15:06:00.354 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources 
augmentor fca2 has connected
got new listener \x00\xf4\xb0\xdcT
2018-10-24 15:06:00.354 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources 
2018-10-24 15:06:00.354 Message Loop Warning message loop in polling mode will cause 2000 context switches per second due to polling on sources ZmqNamedSocket::socket
warning: could not connect to pal1/logger immediately
got configuration message testAgent47_5500
got configuration message testAgent46_5500
got configuration message testAgent10_5500
got configuration message testAgent25_5500
got configuration message testAgent48_5500
got configuration message testAgent39_5500
got configuration message testAgent15_5500
got configuration message testAgent20_5500
got configuration message testAgent33_5500
got configuration message testAgent18_5500
got new listener \x00\xf4\xb0\xdcU
got configuration message testAgent13_5500
got configuration message testAgent34_5500
got configuration message testAgent36_5500
got configuration message testAgent12_5500
got configuration message testAgent7_5500
got configuration message testAgent49_5500
got configuration message testAgent44_5500
got configuration message testAgent1_5500
got configuration message testAgent8_5500
got configuration message testAgent16_5500
got configuration message testAgent17_5500
got configuration message testAgent2_5500
got configuration message testAgent9_5500
got configuration message testAgent3_5500
got configuration message testAgent5_5500
got configuration message testAgent6_5500
got configuration message testAgent21_5500
got configuration message testAgent40_5500
got configuration message testAgent47_5500
got configuration message testAgent4_5500
got configuration message testAgent0_5500
got configuration message testAgent22_5500
got configuration message testAgent14_5500
got configuration message testAgent23_5500
got configuration message testAgent41_5500
got configuration message testAgent24_5500
got configuration message testAgent11_5500
got configuration message testAgent26_5500
got configuration message testAgent28_5500
got configuration message testAgent27_5500
got configuration message testAgent43_5500
got configuration message testAgent29_5500
got configuration message testAgent31_5500
got configuration message testAgent32_5500
got configuration message testAgent35_5500
got configuration message testAgent30_5500
got configuration message testAgent38_5500
got configuration message testAgent37_5500
got configuration message testAgent42_5500
got configuration message testAgent19_5500
got configuration message testAgent45_5500
got configuration message testAgent46_5500
got configuration message testAgent10_5500
got configuration message testAgent25_5500
got configuration message testAgent48_5500
got configuration message testAgent39_5500
got configuration message testAgent15_5500
got configuration message testAgent20_5500
got configuration message testAgent33_5500
got configuration message testAgent18_5500
got configuration message testAgent13_5500
got configuration message testAgent34_5500
got configuration message testAgent36_5500
got configuration message testAgent12_5500
got configuration message testAgent7_5500
got configuration message testAgent49_5500
got configuration message testAgent44_5500
got configuration message testAgent1_5500
got configuration message testAgent8_5500
got configuration message testAgent16_5500
got configuration message testAgent17_5500
got configuration message testAgent2_5500
got configuration message testAgent9_5500
got configuration message testAgent3_5500
got configuration message testAgent5_5500
got configuration message testAgent6_5500
got configuration message testAgent21_5500
got configuration message testAgent40_5500
got configuration message testAgent4_5500
got configuration message testAgent0_5500
got configuration message testAgent22_5500
got configuration message testAgent14_5500
got configuration message testAgent23_5500
got configuration message testAgent41_5500
got configuration message testAgent24_5500
got configuration message testAgent11_5500
got configuration message testAgent26_5500
got configuration message testAgent28_5500
got configuration message testAgent27_5500
got configuration message testAgent43_5500
got configuration message testAgent29_5500
got configuration message testAgent31_5500
got configuration message testAgent32_5500
got configuration message testAgent35_5500
got configuration message testAgent30_5500
got configuration message testAgent38_5500
got configuration message testAgent37_5500
got configuration message testAgent42_5500
got configuration message testAgent19_5500
got configuration message testAgent45_5500
********* calling addSpendAccount for testCampaign49:testStrategy49 for SlaveBanker router2
********* calling addSpendAccount for testCampaign49:testStrategy49 for SlaveBanker router1
testing budgets
budgets tested
sending to localhost:12341
sending to localhost:12340
sending to localhost:16100
starting worker 0
sending to localhost:12341
sending to localhost:12340
sending to localhost:16101
starting worker 1
sending to localhost:12341
sending to localhost:12340
sending to localhost:16100
starting worker 2
sending to localhost:12341
sending to localhost:12340
sending to localhost:16101
starting worker 3
sending to localhost:12341
sending to localhost:12340
sending to localhost:16100
starting worker 4
sending to localhost:12341
sending to localhost:12340
sending to localhost:16101
starting worker 5
sending to localhost:12341
sending to localhost:12340
sending to localhost:16100
starting worker 6
sending to localhost:12341
sending to localhost:12340
sending to localhost:16101
starting worker 7
sending to localhost:12341
sending to localhost:12340
sending to localhost:16100
starting worker 8
sending to localhost:12341
sending to localhost:12340
sending to localhost:16101
starting worker 9
toplevel b:1000000000USD/1M s:0 i:0
  testStrategy0 b:10000000USD/1M s:0 i:0
    pal1 b:100000USD/1M s:0 i:0
    router1 b:100000USD/1M s:0 i:0
    router2 b:100000USD/1M s:0 i:0

testCampaign0: 

                     ------- USD/1M --------
                          credit       debit
  budget in/out       1000000000            
  allocated in/out                  10000000
--------------------------------------------
  balance              990000000            


testCampaign0:testStrategy0: 

                     ------- USD/1M --------
                          credit       debit
  budget in/out         10000000            
  allocated in/out                    300000
--------------------------------------------
  balance                9700000            


testCampaign0:testStrategy0:pal1: 

                     ------- USD/1M --------
                          credit       debit
  budget in/out           100000            
--------------------------------------------
  balance                 100000            


testCampaign0:testStrategy0:router1: 

                     ------- USD/1M --------
                          credit       debit
  budget in/out           100000            
  commit ret/made           1000        1000
--------------------------------------------
  balance                 100000            


testCampaign0:testStrategy0:router2: 

                     ------- USD/1M --------
                          credit       debit
  budget in/out           100000            
  commit ret/made           1000        1000
--------------------------------------------
  balance                 100000            




rtbAgentConfiguration: 
    agentConfigurationService OK  2018-10-24 15:06:02  Alive
rtbBanker: 
    pal1                 OK  2018-10-24 15:06:02  Sync with MasterBanker: OK
    router1              OK  2018-10-24 15:06:02  Sync with MasterBanker: OK
    router2              OK  2018-10-24 15:06:02  Sync with MasterBanker: OK
rtbDataLogger: 
rtbPostAuctionService: 
    pal1                 ERR 2018-10-24 15:06:02  WinLoss pipe: ERROR, CampaignEvent pipe: ERROR, Banker: OK
rtbRequestRouter: 
    router1              ERR 2018-10-24 15:06:02  Connection to PAL: ERROR, Banker: OK
    router2              ERR 2018-10-24 15:06:02  Connection to PAL: ERROR, Banker: OK
2018-10-24 15:06:03.721 MasterBanker Trace 
Latency report for save state
- inPhase1TimeMs: 4
- redisPhase1TimeMs: 2
- redisPhase2TimeMs: 4
- totalTimeMs: 12

2018-10-24 15:06:03.722 MasterBanker Trace 
Latency report for save state
- inPhase1TimeMs: 4
- redisPhase1TimeMs: 2
- redisPhase2TimeMs: 4
- totalTimeMs: 12

banker rqs : pal 5 last delay: 0.045995
banker rqs : router1 5 last delay: 0.042408
banker rqs : router2 5 last delay: 0.042687
SHUTDOWN