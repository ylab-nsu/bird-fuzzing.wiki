## Отчёт по запуску большого количества тестов

1. Test bgp_open_with_optional_params 10000 Success 4540.04 seconds

Check Passed : 10000

Check Failed : 0

Unsupported optional parameter : 8266

Invalid OPEN message : 1734


2. Test bgp_open_optional_param_length 10000 Success 4605.64 seconds

Check Passed : 10000

Check Failed : 0

Invalid OPEN message : 1808

Connection not synchronized : 8146

Restarting protocol uplink : 44

Received: Unknown error : 2



3. Test bgp_open_random_params

Check Passed : 4096

Check Failed : 0

Unsupported optional parameter : 1930

Invalid OPEN message : 2123

Bad message length : 26

Restarting protocol uplink : 17


4. Test bgp_open_version_field 112 Success 49.80 seconds

Check Passed : 112

Check Failed : 0

Unsupported version number : 111

Restarting protocol uplink : 


5. Test fuzz_open_asn 140 Success 62.24 seconds

Check Passed : 140

Check Failed : 0

Bad peer AS : 140


6. Test fuzz_open_hold_time 140 Success 63.02 seconds

Check Passed : 140

Check Failed : 0

Restarting protocol uplink : 138

Unacceptable hold time : 2


7. Test fuzz_open_identifier 140 Success 64.16 seconds

Check Passed : 140

Check Failed : 0

Bad BGP identifier : 1

Restarting protocol uplink : 139


8. Test fuzz_notification

Check Passed : 4096

Check Failed : 0

Received: Unknown error : 4077

Bad message length : 19


9. Test BGP_UPDATE_fuzz_withdrawn_len 140 Success 73.20 seconds

Check Passed : 140

Check Failed : 0

Malformed attribute list : 139

Restarting protocol uplink : 1


10. Test BGP_UPDATE_fuzz_withdrawn_routes 10000 Success 4539.17 seconds

Check Passed : 10000

Check Failed : 0

Malformed attribute list : 10000


11. Test BGP_UPDATE_fuzz_path_attr_len 140 Success 65.10 seconds

Check Passed : 140

Check Failed : 0

Restarting protocol uplink : 1

Malformed attribute list : 139


12. Test BGP_UPDATE_fuzz_path_attrs 10000 Success 4556.47 seconds

Check Passed : 10000

Check Failed : 0

Invalid route : 10000


13. Test BGP_UPDATE_fuzz_nlri 10000 Success 4556.47 seconds

Check Passed : 9999

Check Failed : 1

Malformed attribute list : 9068

Restarting protocol uplink : 932

Test Case: 6720: bgp_open_5->BGP_KEEPALIVE5->BGP_UPDATE_fuzz_nlri:[BGP_UPDATE_fuzz_nlri.HEADER.UPDATE.nlri_prefix_len:74, BGP_UPDATE_fuzz_nlri.HEADER.UPDATE.nlri_prefix_addr:7] - bgp_open_5>

Send: ffffffffffffffffffffffffffffffff001d0104fdea00f0c012641400

Recv: ffffffffffffffffffffffffffffffff00350104fde900f0c0a8640a18021601040001000102004002007841040000fde946004700ffffffffffffffffffffffffffffffff001304

Send: ffffffffffffffffffffffffffffffff001304

Recv: ffffffffffffffffffffffffffffffff00170200000000

Send: ffffffffffffffffffffffffffffffff001b020000000057414141

2025-03-13 16:05:50.936 <RMT> uplink: Error: Malformed attribute list

Check Passed: No crash detected.

Test Case: 6721: bgp_open_5->BGP_KEEPALIVE5->BGP_UPDATE_fuzz_nlri:[BGP_UPDATE_fuzz_nlri.HEADER.UPDATE.nlri_prefix_len:74, BGP_UPDATE_fuzz_nlri.HEADER.UPDATE.nlri_prefix_addr:8] - bgp_open_5>

Send: ffffffffffffffffffffffffffffffff001d0104fdea00f0c012641400

Recv:

Check Failed: Target connection reset.

2025-03-13 16:05:50.936 <RMT> uplink: Error: Malformed attribute list

 



