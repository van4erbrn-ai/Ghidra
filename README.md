SONY A7V / LIBJIRITSU STATIC TRACE
PROGRAM: libJiritsu.so
IMAGE BASE: 00100000
FUNCTION COUNT: 565
TARGET COUNT: 37

==================================================
RELEVANT FUNCTION INDEX
0010b8ac  cmd_high_capacity_send_file
0010bdf8  cmd_high_capacity_get_file
00109570  adj_cmd_set_file_path
001098b4  adj_cmd_set_file
0010a744  adj_cmd_set_file2
00109bd8  adj_cmd_get_file
0010a050  adj_cmd_get_file2
0010ba60  adj_cmd_get_file_hash
00109f14  get_access_filename
00109798  get_jiritsu_area_filename
0010c73c  jit_thread
0010c3d8  req
00109698  ramdisk_mount
00109710  ramdisk_umount
0010f520  ~FileAccessException
00107360  jiritsu_cpp_logrec
001079c8  sys_file_copy
00109218  cmd_jiritsu_get_version
0010b49c  adj_cmd_set_firm
001072f8  jiritsu_cpp_logrec
00112d74  ExecuteSenserCommand
00107298  jiritsu_cppdump_logrec
0010c724  ~CImJiritsu
001074a8  CFileAccess
0010aea4  adj_cmd_compare_media
00108f14  packet_set_process_req_raw_data
0010c388  CImJiritsu
0010911c  adj_cmd_get_file_list
0010d6a4  jiritsu_logrec
001074f0  jiritsu_init
00107648  jiritsu_exit
001076a4  jiritsu_sus
001076f8  jiritsu_res
001077e4  jiritsu_inact
001077e8  jiritsu_act
001077ec  jiritsu_thread
0010f534  ~FileAccessException

==================================================
FUNCTION DETAILS

==================================================
FUNCTION: cmd_high_capacity_send_file
ENTRY: 0010b8ac
BODY: 0010b8ac - 0010b9f3
THUNK: false

CALLERS:
  cmd_high_capacity_send_file [0010b8ac] at 001068dc

CALLEES:
  001068dc -> cmd_high_capacity_send_file [0010b8ac]
  0010b8e0 -> packet_set_error [00108ea0]
  0010b8f4 -> ~DmmMgr [0010d920]
  0010b8fc -> operator.delete [EXTERNAL:00000026]
  0010b908 -> CheckUnitType [00107220]
  0010b914 -> operator.new [EXTERNAL:00000028]
  0010b920 -> DmmMgr [0010dd88]
  0010b97c -> adj_cmd_set_firm [0010b49c]
  0010b988 -> dmm_free [0010d8fc]
  0010b99c -> ~DmmMgr [0010d920]
  0010b9a4 -> operator.delete [EXTERNAL:00000026]
  0010b9b8 -> adj_cmd_set_file [001098b4]
  0010b9c4 -> adj_cmd_compare_media [0010aea4]
  0010b9d4 -> adj_cmd_set_file_path [00109570]
  0010b9e4 -> adj_cmd_set_file2 [0010a744]

==================================================
FUNCTION: cmd_high_capacity_get_file
ENTRY: 0010bdf8
BODY: 0010bdf8 - 0010c003
THUNK: false

CALLERS:
  cmd_high_capacity_get_file [0010bdf8] at 001060dc

CALLEES:
  001060dc -> cmd_high_capacity_get_file [0010bdf8]
  0010be38 -> ~DmmMgr [0010d920]
  0010be40 -> operator.delete [EXTERNAL:00000026]
  0010be54 -> operator.new [EXTERNAL:00000028]
  0010be60 -> DmmMgr [0010dd88]
  0010be70 -> CheckUnitType [00107220]
  0010be7c -> operator.new [EXTERNAL:00000028]
  0010be88 -> DmmMgr [0010dd88]
  0010bef4 -> adj_cmd_get_file [00109bd8]
  0010bf08 -> dmm_free [0010d8fc]
  0010bf1c -> ~DmmMgr [0010d920]
  0010bf24 -> operator.delete [EXTERNAL:00000026]
  0010bf48 -> adj_cmd_get_file_list [0010911c]
  0010bf64 -> adj_cmd_get_file_hash [0010ba60]
  0010bf80 -> adj_cmd_get_file2 [0010a050]
  0010bf94 -> jiritsu_cpp_logrec [001072f8]
  0010bfac -> ExecuteSenserCommand [00112d74]
  0010bfbc -> dmm_free [0010d8fc]
  0010bfd0 -> ~DmmMgr [0010d920]
  0010bfd8 -> operator.delete [EXTERNAL:00000026]
  0010bff0 -> packet_set_error [00108ea0]

==================================================
FUNCTION: adj_cmd_set_file_path
ENTRY: 00109570
BODY: 00109570 - 00109697
THUNK: false

CALLERS:
  adj_cmd_set_file_path [00109570] at 0010660c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9d4

CALLEES:
  0010660c -> adj_cmd_set_file_path [00109570]
  001095ac -> jiritsu_cpp_logrec [00107360]
  001095c4 -> CheckUnitType [00107220]
  001095d4 -> dmm_alloc [0010dd1c]
  001095f8 -> free [EXTERNAL:00000013]
  00109604 -> calloc [EXTERNAL:00000004]
  00109618 -> memcpy [EXTERNAL:00000003]
  00109660 -> free [EXTERNAL:00000013]

==================================================
FUNCTION: adj_cmd_set_file
ENTRY: 001098b4
BODY: 001098b4 - 00109bd7
THUNK: false

CALLERS:
  adj_cmd_set_file [001098b4] at 00106b0c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9b8

CALLEES:
  00106b0c -> adj_cmd_set_file [001098b4]
  00109914 -> sys_mount [00108040]
  00109924 -> get_jiritsu_area_filename [00109798]
  0010993c -> strcmp [EXTERNAL:00000043]
  00109950 -> strcmp [EXTERNAL:00000043]
  00109964 -> strcmp [EXTERNAL:00000043]
  00109974 -> sys_file_chk_exist [00108224]
  0010998c -> globfree [EXTERNAL:0000004e]
  001099b4 -> jiritsu_cpp_logrec [00107360]
  001099d4 -> CheckUnitType [00107220]
  001099e0 -> dmm_alloc [0010dd1c]
  00109a08 -> libCommuTalk [00112f18]
  00109a18 -> open [EXTERNAL:0000000c]
  00109a34 -> jiritsu_cpp_logrec [00107360]
  00109a3c -> strlen [EXTERNAL:00000006]
  00109a54 -> jiritsu_cppdump_logrec [00107298]
  00109a74 -> write [EXTERNAL:00000045]
  00109a80 -> fsync [EXTERNAL:00000030]
  00109a88 -> close [EXTERNAL:00000041]
  00109aa4 -> jiritsu_cpp_logrec [00107360]
  00109ac4 -> strcmp [EXTERNAL:00000043]
  00109ae4 -> jiritsu_cppdump_logrec [00107298]
  00109af0 -> dlopen [EXTERNAL:00000021]
  00109b08 -> jiritsu_cppdump_logrec [00107298]
  00109b2c -> __stack_chk_fail [EXTERNAL:00000008]
  00109b30 -> dlclose [EXTERNAL:00000025]
  00109b70 -> glob [EXTERNAL:0000002e]
  00109b9c -> FUN_00113148 [00113148]

==================================================
FUNCTION: adj_cmd_set_file2
ENTRY: 0010a744
BODY: 0010a744 - 0010abdf
THUNK: false

CALLERS:
  adj_cmd_set_file2 [0010a744] at 0010659c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9e4

CALLEES:
  0010659c -> adj_cmd_set_file2 [0010a744]
  0010a78c -> CFileAccess [001074a8]
  0010a79c -> memset [EXTERNAL:00000014]
  0010a7e8 -> free [EXTERNAL:00000013]
  0010a7f8 -> close [0010f840]
  0010a818 -> __stack_chk_fail [EXTERNAL:00000008]
  0010a82c -> sys_mount [00108040]
  0010a858 -> get_access_filename [00109f14]
  0010a87c -> CheckUnitType [00107220]
  0010a888 -> dmm_alloc [0010dd1c]
  0010a8dc -> operator.delete[] [EXTERNAL:00000039]
  0010a8fc -> operator.new[] [EXTERNAL:00000001]
  0010a930 -> memcpy [EXTERNAL:00000003]
  0010a968 -> strcmp [EXTERNAL:00000043]
  0010a97c -> strcmp [EXTERNAL:00000043]
  0010a990 -> strcmp [EXTERNAL:00000043]
  0010a9a0 -> sys_file_chk_exist [00108224]
  0010a9c8 -> sys_get_dir_size [0010a5f4]
  0010a9ec -> jiritsu_cpp_logrec [00107360]
  0010a9f8 -> sys_dir_create2 [00107964]
  0010aa0c -> jiritsu_cpp_logrec [001072f8]
  0010aa24 -> CheckUnitType [00107220]
  0010aa30 -> dmm_alloc [0010dd1c]
  0010aa58 -> libCommuTalk [00112f18]
  0010aa68 -> open [0010fe6c]
  0010aa84 -> jiritsu_cpp_logrec [00107360]
  0010aa8c -> strlen [EXTERNAL:00000006]
  0010aaa4 -> jiritsu_cppdump_logrec [00107298]
  0010aac4 -> write [0011039c]
  0010aadc -> fsync [0010f6d4]
  0010aae4 -> close [0010f840]
  0010ab00 -> jiritsu_cpp_logrec [00107360]
  0010ab14 -> strcmp [EXTERNAL:00000043]
  0010ab30 -> jiritsu_cppdump_logrec [00107298]
  0010ab3c -> dlopen [EXTERNAL:00000021]
  0010ab54 -> jiritsu_cppdump_logrec [00107298]
  0010ab5c -> dlclose [EXTERNAL:00000025]

==================================================
FUNCTION: adj_cmd_get_file
ENTRY: 00109bd8
BODY: 00109bd8 - 00109f13
THUNK: false

CALLERS:
  adj_cmd_get_file [00109bd8] at 00106f2c
  cmd_high_capacity_get_file [0010bdf8] at 0010bef4

CALLEES:
  00106f2c -> adj_cmd_get_file [00109bd8]
  00109c24 -> CFileAccess [001074a8]
  00109c48 -> memset [EXTERNAL:00000014]
  00109c80 -> sys_mount [00108040]
  00109c8c -> get_jiritsu_area_filename [00109798]
  00109cb0 -> stat [00110d50]
  00109cc4 -> strlen [EXTERNAL:00000006]
  00109ce0 -> __strncat_chk [EXTERNAL:0000000a]
  00109ce8 -> strlen [EXTERNAL:00000006]
  00109d18 -> jiritsu_cpp_logrec [001072f8]
  00109d2c -> memcpy [EXTERNAL:00000003]
  00109d3c -> strlen [EXTERNAL:00000006]
  00109d54 -> jiritsu_cppdump_logrec [00107298]
  00109d80 -> CheckUnitType [00107220]
  00109d8c -> dmm_alloc [0010dd1c]
  00109da8 -> open [0010fe6c]
  00109dbc -> jiritsu_cpp_logrec [001072f8]
  00109dc4 -> strlen [EXTERNAL:00000006]
  00109ddc -> jiritsu_cppdump_logrec [00107298]
  00109e04 -> read [00110110]
  00109e20 -> fsync [0010f6d4]
  00109e28 -> close [0010f840]
  00109e44 -> jiritsu_cpp_logrec [00107360]
  00109e68 -> libCommuTalk [00112f18]
  00109e84 -> close [0010f840]
  00109ea0 -> __stack_chk_fail [EXTERNAL:00000008]

==================================================
FUNCTION: adj_cmd_get_file2
ENTRY: 0010a050
BODY: 0010a050 - 0010a4ab
THUNK: false

CALLERS:
  adj_cmd_get_file2 [0010a050] at 001061dc
  cmd_high_capacity_get_file [0010bdf8] at 0010bf80

CALLEES:
  001061dc -> adj_cmd_get_file2 [0010a050]
  0010a09c -> CFileAccess [001074a8]
  0010a0bc -> memset [EXTERNAL:00000014]
  0010a104 -> sys_mount [00108040]
  0010a128 -> get_access_filename [00109f14]
  0010a178 -> CheckUnitType [00107220]
  0010a184 -> dmm_alloc [0010dd1c]
  0010a1a0 -> memcpy [EXTERNAL:00000003]
  0010a1c0 -> free [EXTERNAL:00000013]
  0010a1cc -> close [0010f840]
  0010a1e8 -> __stack_chk_fail [EXTERNAL:00000008]
  0010a22c -> CFileAccess [001074a8]
  0010a244 -> open [0010fe6c]
  0010a260 -> write [0011039c]
  0010a280 -> fsync [0010f6d4]
  0010a288 -> close [0010f840]
  0010a28c -> sync [EXTERNAL:0000000f]
  0010a2b0 -> snprintf [EXTERNAL:00000033]
  0010a2b8 -> close [0010f840]
  0010a2c4 -> stat [00110d50]
  0010a2d0 -> strlen [EXTERNAL:00000006]
  0010a2e8 -> jiritsu_cppdump_logrec [00107298]
  0010a318 -> CheckUnitType [00107220]
  0010a324 -> dmm_alloc [0010dd1c]
  0010a340 -> memset [EXTERNAL:00000014]
  0010a350 -> open [0010fe6c]
  0010a368 -> jiritsu_cpp_logrec [00107360]
  0010a370 -> strlen [EXTERNAL:00000006]
  0010a388 -> jiritsu_cppdump_logrec [00107298]
  0010a3b0 -> read [00110110]
  0010a3cc -> fsync [0010f6d4]
  0010a3d4 -> close [0010f840]
  0010a3f0 -> jiritsu_cpp_logrec [00107360]
  0010a414 -> libCommuTalk [00112f18]

==================================================
FUNCTION: adj_cmd_get_file_hash
ENTRY: 0010ba60
BODY: 0010ba60 - 0010bdf7
THUNK: false

CALLERS:
  adj_cmd_get_file_hash [0010ba60] at 0010655c
  cmd_high_capacity_get_file [0010bdf8] at 0010bf64

CALLEES:
  0010655c -> adj_cmd_get_file_hash [0010ba60]
  0010baac -> CFileAccess [001074a8]
  0010bad0 -> memset [EXTERNAL:00000014]
  0010bb08 -> sys_mount [00108040]
  0010bb14 -> get_jiritsu_area_filename [00109798]
  0010bb2c -> strcmp [EXTERNAL:00000043]
  0010bb40 -> strcmp [EXTERNAL:00000043]
  0010bb5c -> stat [00110d50]
  0010bb70 -> strlen [EXTERNAL:00000006]
  0010bb8c -> __strncat_chk [EXTERNAL:0000000a]
  0010bb94 -> strlen [EXTERNAL:00000006]
  0010bbbc -> jiritsu_cpp_logrec [001072f8]
  0010bbd0 -> memcpy [EXTERNAL:00000003]
  0010bbe0 -> strlen [EXTERNAL:00000006]
  0010bbf8 -> jiritsu_cppdump_logrec [00107298]
  0010bc18 -> CheckUnitType [00107220]
  0010bc24 -> dmm_alloc [0010dd1c]
  0010bc40 -> memset [EXTERNAL:00000014]
  0010bc50 -> open [0010fe6c]
  0010bc68 -> jiritsu_cpp_logrec [00107360]
  0010bc70 -> strlen [EXTERNAL:00000006]
  0010bc88 -> jiritsu_cppdump_logrec [00107298]
  0010bcac -> read [00110110]
  0010bcc4 -> fsync [0010f6d4]
  0010bccc -> close [0010f840]
  0010bce8 -> jiritsu_cpp_logrec [00107360]
  0010bd08 -> libCommuTalk [00112f18]
  0010bd20 -> libCommuMD5 [00113080]
  0010bd30 -> memset [EXTERNAL:00000014]
  0010bd58 -> dump_debug [0010ba5c]
  0010bd68 -> close [0010f840]
  0010bd84 -> __stack_chk_fail [EXTERNAL:00000008]

==================================================
FUNCTION: get_access_filename
ENTRY: 00109f14
BODY: 00109f14 - 0010a04f
THUNK: false

CALLERS:
  get_access_filename [00109f14] at 00106e3c
  adj_cmd_get_file2 [0010a050] at 0010a128
  cmd_file_delete2 [0010a4ac] at 0010a514
  adj_cmd_set_file2 [0010a744] at 0010a858

CALLEES:
  00106e3c -> get_access_filename [00109f14]
  00109f40 -> memset [EXTERNAL:00000014]
  00109fa4 -> snprintf [EXTERNAL:00000033]
  00109fec -> strlen [EXTERNAL:00000006]
  00109ffc -> strncmp [EXTERNAL:00000029]
  0010a03c -> __snprintf_chk [EXTERNAL:0000001a]

==================================================
FUNCTION: get_jiritsu_area_filename
ENTRY: 00109798
BODY: 00109798 - 00109837
THUNK: false

CALLERS:
  get_jiritsu_area_filename [00109798] at 001064dc
  cmd_file_delete [00109838] at 00109878
  adj_cmd_set_file [001098b4] at 00109924
  adj_cmd_get_file [00109bd8] at 00109c8c
  adj_cmd_get_file_hash [0010ba60] at 0010bb14

CALLEES:
  001064dc -> get_jiritsu_area_filename [00109798]

==================================================
FUNCTION: jit_thread
ENTRY: 0010c73c
BODY: 0010c73c - 0010d1c7
THUNK: false

CALLERS:
  jit_thread [0010c73c] at 001061ec
  jiritsu_thread [001077ec] at 001077fc

CALLEES:
  001061ec -> jit_thread [0010c73c]
  0010c798 -> FUN_0010c2a4 [0010c2a4]
  0010c7b8 -> jiritsu_cpp_logrec [001072f8]
  0010c7cc -> jiritsu_cpp_logrec [00107360]
  0010c7d0 -> osal_thread_id [EXTERNAL:00000065]
  0010c7d8 -> osal_set_cpu [EXTERNAL:0000006c]
  0010c7f8 -> jiritsu_cpp_logrec [00107360]
  0010c808 -> osal_rcv_msg_tmo [EXTERNAL:00000069]
  0010c820 -> jiritsu_cpp_logrec [00107360]
  0010c844 -> jiritsu_cpp_logrec [001072f8]
  0010c874 -> FUN_0010c2a4 [0010c2a4]
  0010c884 -> open [EXTERNAL:0000000c]
  0010c89c -> jiritsu_cpp_logrec [001072f8]
  0010c8ac -> FUN_00113158 [00113158]
  0010c8c4 -> close [EXTERNAL:00000041]
  0010c8d4 -> FUN_00113148 [00113148]
  0010c8fc -> FUN_0010c2a4 [0010c2a4]
  0010c90c -> sys_mount [00108040]
  0010c920 -> FUN_0010c2a4 [0010c2a4]
  0010c930 -> FUN_00113148 [00113148]
  0010c958 -> jiritsu_cppdump_logrec [00107298]
  0010c97c -> jiritsu_cppdump_logrec [00107298]
  0010c990 -> release [0010c6a0]
  0010c99c -> sys_file_chk_exist [00108224]
  0010c9ac -> sys_file_chk_exist [00108224]
  0010c9d0 -> jiritsu_cpp_logrec [001072f8]
  0010c9e4 -> UI_PrintString [0010f370]
  0010c9f0 -> sys_tar_extract [001084d0]
  0010ca04 -> jiritsu_cpp_logrec [001072f8]
  0010ca1c -> UI_PrintString [0010f370]
  0010ca2c -> sys_file_remove [00108350]
  0010ca3c -> sys_file_remove [00108350]
  0010ca54 -> jiritsu_cpp_logrec [001072f8]
  0010ca6c -> UI_PrintString [0010f370]
  0010ca88 -> UI_PrintString [0010f370]
  0010ca98 -> FUN_0010c2a4 [0010c2a4]
  0010caac -> ramdisk_mount [00109698]
  0010cac0 -> jiritsu_cpp_logrec [001072f8]
  0010cad4 -> FUN_0010c2a4 [0010c2a4]
  0010cae4 -> FUN_0010c2a4 [0010c2a4]
  0010caf8 -> sys_file_copy [001079c8]
  0010cb0c -> jiritsu_cpp_logrec [001072f8]
  0010cb24 -> FUN_0010c2a4 [0010c2a4]
  0010cb34 -> FUN_0010c2a4 [0010c2a4]
  0010cb44 -> FUN_0010c2a4 [0010c2a4]
  0010cb50 -> dlopen [EXTERNAL:00000021]
  0010cb58 -> dlerror [EXTERNAL:00000017]
  0010cb68 -> strlen [EXTERNAL:00000006]
  0010cb80 -> jiritsu_cppdump_logrec [00107298]
  0010cb98 -> FUN_0010c2a4 [0010c2a4]
  0010cba8 -> FUN_0010c2a4 [0010c2a4]
  0010cbb8 -> dlsym [EXTERNAL:00000011]
  0010cbc0 -> dlerror [EXTERNAL:00000017]
  0010cbcc -> strlen [EXTERNAL:00000006]
  0010cbe4 -> jiritsu_cppdump_logrec [00107298]
  0010cbfc -> FUN_0010c2a4 [0010c2a4]
  0010cc0c -> FUN_0010c2a4 [0010c2a4]
  0010cc28 -> jiritsu_cpp_logrec [001072f8]
  0010cc40 -> FUN_0010c2a4 [0010c2a4]
  0010cc50 -> FUN_0010c2a4 [0010c2a4]
  0010cc60 -> dlsym [EXTERNAL:00000011]
  0010cc68 -> dlerror [EXTERNAL:00000017]
  0010cc74 -> strlen [EXTERNAL:00000006]
  0010cc8c -> jiritsu_cppdump_logrec [00107298]
  0010cca4 -> FUN_0010c2a4 [0010c2a4]
  0010ccc0 -> FUN_0010c2a4 [0010c2a4]
  0010cccc -> open [EXTERNAL:0000000c]
  0010cce4 -> jiritsu_cpp_logrec [001072f8]
  0010cd08 -> read [EXTERNAL:0000001c]
  0010cd10 -> close [EXTERNAL:00000041]
  0010cd20 -> FUN_0010c2a4 [0010c2a4]
  0010cd30 -> open [EXTERNAL:0000000c]
  0010cd3c -> close [EXTERNAL:00000041]
  0010cd5c -> strlen [EXTERNAL:00000006]
  0010cd78 -> jiritsu_cppdump_logrec [00107298]
  0010cd88 -> FUN_00113148 [00113148]
  0010cdb8 -> strlen [EXTERNAL:00000006]
  0010cdd0 -> jiritsu_cppdump_logrec [00107298]
  0010cde4 -> fopen [EXTERNAL:00000040]
  0010ce14 -> __fprintf_chk [EXTERNAL:00000016]
  0010ce1c -> fflush [EXTERNAL:00000035]
  0010ce24 -> fclose [EXTERNAL:0000000d]
  0010ce38 -> UI_PrintString [0010f370]
  0010ce50 -> UI_PrintString [0010f370]
  0010ce78 -> req [0010c3d8]
  0010ce8c -> jiritsu_cpp_logrec [001072f8]
  0010cea4 -> FUN_0010c2a4 [0010c2a4]
  0010ced4 -> strlen [EXTERNAL:00000006]
  0010ceec -> jiritsu_cppdump_logrec [00107298]
  0010cf00 -> fopen [EXTERNAL:00000040]
  0010cf1c -> __fprintf_chk [EXTERNAL:00000016]
  0010cf24 -> fflush [EXTERNAL:00000035]
  0010cf2c -> fclose [EXTERNAL:0000000d]
  0010cf40 -> UI_PrintString [0010f370]
  0010cf68 -> unlink [EXTERNAL:00000023]
  0010cf74 -> strchr [EXTERNAL:00000015]
  0010cfa4 -> req [0010c3d8]
  0010cfc4 -> jiritsu_cpp_logrec [001072f8]
  0010cfdc -> FUN_0010c2a4 [0010c2a4]
  0010cfe8 -> osal_free_msg [EXTERNAL:00000083]
  0010d004 -> memset [EXTERNAL:00000014]
  0010d018 -> strcpy [EXTERNAL:0000001d]
  0010d03c -> FUN_0010c2a4 [0010c2a4]
  0010d04c -> dlsym [EXTERNAL:00000011]
  0010d054 -> dlerror [EXTERNAL:00000017]
  0010d060 -> strlen [EXTERNAL:00000006]
  0010d078 -> jiritsu_cppdump_logrec [00107298]
  0010d090 -> FUN_0010c2a4 [0010c2a4]
  0010d0b0 -> open [EXTERNAL:0000000c]
  0010d0c4 -> jiritsu_cpp_logrec [001072f8]
  0010d0d0 -> close [EXTERNAL:00000041]
  0010d0e0 -> FUN_0010c2a4 [0010c2a4]
  0010d0f8 -> unlink [EXTERNAL:00000023]
  0010d114 -> strlen [EXTERNAL:00000006]
  0010d12c -> jiritsu_cppdump_logrec [00107298]
  0010d150 -> jiritsu_cpp_logrec [001072f8]
  0010d158 -> release [0010c6a0]
  0010d17c -> FUN_0010c2a4 [0010c2a4]
  0010d19c -> __stack_chk_fail [EXTERNAL:00000008]

==================================================
FUNCTION: req
ENTRY: 0010c3d8
BODY: 0010c3d8 - 0010c4c3
THUNK: false

CALLERS:
  req [0010c3d8] at 00106b5c
  init [0010c4c4] at 0010c5c8
  exit [0010c604] at 0010c650
  jit_thread [0010c73c] at 0010ce78
  jit_thread [0010c73c] at 0010cfa4
  run [0010d1c8] at 0010d23c
  run [0010d1c8] at 0010d2d4
  stop [0010d2e8] at 0010d31c

CALLEES:
  00106b5c -> req [0010c3d8]
  0010c430 -> osal_valloc_msg_wait [EXTERNAL:0000006b]
  0010c444 -> osal_set_msg_src [EXTERNAL:00000057]
  0010c458 -> osal_free_msg [EXTERNAL:00000083]
  0010c474 -> __stack_chk_fail [EXTERNAL:00000008]
  0010c48c -> osal_snd_msg [EXTERNAL:00000068]

==================================================
FUNCTION: ramdisk_mount
ENTRY: 00109698
BODY: 00109698 - 0010970f
THUNK: false

CALLERS:
  ramdisk_mount [00109698] at 00106b6c
  adj_cmd_set_firm [0010b49c] at 0010b6b8
  jit_thread [0010c73c] at 0010caac

CALLEES:
  00106b6c -> ramdisk_mount [00109698]
  001096b0 -> __errno_location [EXTERNAL:0000003a]
  001096c0 -> sys_dir_create [00107908]
  001096e0 -> mount [EXTERNAL:00000024]
  001096f8 -> jiritsu_cpp_logrec [00107360]

==================================================
FUNCTION: ramdisk_umount
ENTRY: 00109710
BODY: 00109710 - 00109797
THUNK: false

CALLERS:
  ramdisk_umount [00109710] at 001068cc
  adj_cmd_set_firm [0010b49c] at 0010b724
  adj_cmd_set_firm [0010b49c] at 0010b790
  adj_cmd_set_firm [0010b49c] at 0010b7e0
  release [0010c6a0] at 0010c714

CALLEES:
  001068cc -> ramdisk_umount [00109710]
  00109724 -> sys_file_chk_exist [00108224]
  00109738 -> umount2 [EXTERNAL:0000003b]
  00109740 -> __errno_location [EXTERNAL:0000003a]
  0010975c -> jiritsu_cpp_logrec [00107360]
  00109774 -> umount [EXTERNAL:00000042]
  00109780 -> sys_dir_remove [001082e0]

==================================================
FUNCTION: ~FileAccessException
ENTRY: 0010f520
BODY: 0010f520 - 0010f533
THUNK: false

CALLERS:
  ~FileAccessException [0010f520] at 0010607c
  ~FileAccessException [0010f534] at 0010f544

CALLEES:
  0010607c -> ~FileAccessException [0010f520]
  0010f530 -> ~runtime_error [EXTERNAL:00000032]

==================================================
FUNCTION: jiritsu_cpp_logrec
ENTRY: 00107360
BODY: 00107360 - 001073d3
THUNK: false

CALLERS:
  jiritsu_cpp_logrec [00107360] at 0010615c
  jiritsu_init [001074f0] at 001075e8
  jiritsu_res [001076f8] at 001077b8
  sys_file_chk_exist [00108224] at 00108288
  sys_tar_process [001083c0] at 0010847c
  sys_set_timeofday [001084ec] at 001085a4
  cmd_format [00108860] at 00108930
  cmd_format [00108860] at 00108b5c
  cmd_jiritsu_get_version [00109218] at 001092e8
  cmd_jiritsu_get_version [00109218] at 0010933c
  cmd_jiritsu_get_version [00109218] at 001093a8
  adj_cmd_set_file_path [00109570] at 001095ac
  ramdisk_mount [00109698] at 001096f8
  ramdisk_umount [00109710] at 0010975c
  adj_cmd_set_file [001098b4] at 001099b4
  adj_cmd_set_file [001098b4] at 00109a34
  adj_cmd_set_file [001098b4] at 00109aa4
  adj_cmd_get_file [00109bd8] at 00109e44
  adj_cmd_get_file2 [0010a050] at 0010a368
  adj_cmd_get_file2 [0010a050] at 0010a3f0
  adj_cmd_set_file2 [0010a744] at 0010a9ec
  adj_cmd_set_file2 [0010a744] at 0010aa84
  adj_cmd_set_file2 [0010a744] at 0010ab00
  adj_cmd_compare_media [0010aea4] at 0010af98
  adj_cmd_compare_media [0010aea4] at 0010affc
  adj_cmd_compare_media [0010aea4] at 0010b06c
  adj_cmd_compare_media [0010aea4] at 0010b0f0
  adj_cmd_set_firm [0010b49c] at 0010b6fc
  adj_cmd_set_firm [0010b49c] at 0010b76c
  adj_cmd_set_firm [0010b49c] at 0010b780
  adj_cmd_get_file_hash [0010ba60] at 0010bc68
  adj_cmd_get_file_hash [0010ba60] at 0010bce8
  init [0010c4c4] at 0010c50c
  jit_thread [0010c73c] at 0010c7cc
  jit_thread [0010c73c] at 0010c7f8
  jit_thread [0010c73c] at 0010c820
  sync_free_dmm_buffer [0010d73c] at 0010d870
  sync_free_dmm_buffer [0010d73c] at 0010d8c0
  sync_alloc_dmm_buffer [0010da38] at 0010dab4
  sync_alloc_dmm_buffer [0010da38] at 0010dbb0
  sync_alloc_dmm_buffer [0010da38] at 0010dbf0

CALLEES:
  0010615c -> jiritsu_cpp_logrec [00107360]
  001073ac -> jiritsu_logrec [0010d6a4]
  001073c4 -> __stack_chk_fail [EXTERNAL:00000008]

==================================================
FUNCTION: sys_file_copy
ENTRY: 001079c8
BODY: 001079c8 - 00107b0b
THUNK: false

CALLERS:
  sys_file_copy [001079c8] at 0010632c
  jit_thread [0010c73c] at 0010caf8

CALLEES:
  0010632c -> sys_file_copy [001079c8]
  00107a00 -> open [EXTERNAL:0000000c]
  00107a10 -> FUN_00113158 [00113158]
  00107a1c -> sys_dir_create2 [00107964]
  00107a34 -> open [EXTERNAL:0000000c]
  00107a44 -> __errno_location [EXTERNAL:0000003a]
  00107a58 -> read [EXTERNAL:0000001c]
  00107a70 -> write [EXTERNAL:00000045]
  00107a88 -> fsync [EXTERNAL:00000030]
  00107a90 -> close [EXTERNAL:00000041]
  00107a9c -> close [EXTERNAL:00000041]
  00107ab8 -> __stack_chk_fail [EXTERNAL:00000008]

==================================================
FUNCTION: cmd_jiritsu_get_version
ENTRY: 00109218
BODY: 00109218 - 001093ff
THUNK: false

CALLERS:
  cmd_jiritsu_get_version [00109218] at 0010647c

CALLEES:
  0010647c -> cmd_jiritsu_get_version [00109218]
  00109260 -> memset [EXTERNAL:00000014]
  0010927c -> open [EXTERNAL:0000000c]
  00109288 -> __errno_location [EXTERNAL:0000003a]
  001092ac -> jiritsu_cppdump_logrec [00107298]
  001092d4 -> __stack_chk_fail [EXTERNAL:00000008]
  001092e8 -> jiritsu_cpp_logrec [00107360]
  00109300 -> jiritsu_cppdump_logrec [00107298]
  00109318 -> read [EXTERNAL:0000001c]
  00109324 -> close [EXTERNAL:00000041]
  0010933c -> jiritsu_cpp_logrec [00107360]
  00109360 -> sys_split [0010805c]
  0010936c -> strlen [EXTERNAL:00000006]
  00109384 -> jiritsu_cpp_logrec [001072f8]
  001093a8 -> jiritsu_cpp_logrec [00107360]
  001093c4 -> memset [EXTERNAL:00000014]
  001093d4 -> memcpy [EXTERNAL:00000003]

==================================================
FUNCTION: adj_cmd_set_firm
ENTRY: 0010b49c
BODY: 0010b49c - 0010b8ab
THUNK: false

CALLERS:
  adj_cmd_set_firm [0010b49c] at 0010648c
  cmd_high_capacity_send_file [0010b8ac] at 0010b97c

CALLEES:
  0010648c -> adj_cmd_set_firm [0010b49c]
  0010b4fc -> jiritsu_cpp_logrec [001072f8]
  0010b514 -> sys_file_chk_exist [00108224]
  0010b52c -> jiritsu_cpp_logrec [001072f8]
  0010b548 -> sys_mount [00108040]
  0010b560 -> jiritsu_cpp_logrec [001072f8]
  0010b588 -> sys_tar_compress [001084dc]
  0010b5a0 -> jiritsu_cpp_logrec [001072f8]
  0010b5c4 -> __stack_chk_fail [EXTERNAL:00000008]
  0010b5d4 -> sys_file_md5hash [00107814]
  0010b5fc -> sys_file_create3 [00107fac]
  0010b61c -> CheckUnitType [00107220]
  0010b628 -> dmm_alloc [0010dd1c]
  0010b640 -> jiritsu_cpp_logrec [001072f8]
  0010b664 -> sys_binary_md5hash [00113080]
  0010b678 -> sys_file_create3 [00107fac]
  0010b6a0 -> libCommuTalk [00112f18]
  0010b6b8 -> ramdisk_mount [00109698]
  0010b6d8 -> open [EXTERNAL:0000000c]
  0010b6fc -> jiritsu_cpp_logrec [00107360]
  0010b718 -> jiritsu_cppdump_logrec [00107298]
  0010b724 -> ramdisk_umount [00109710]
  0010b738 -> write [EXTERNAL:00000045]
  0010b744 -> fsync [EXTERNAL:00000030]
  0010b74c -> close [EXTERNAL:00000041]
  0010b758 -> __errno_location [EXTERNAL:0000003a]
  0010b76c -> jiritsu_cpp_logrec [00107360]
  0010b780 -> jiritsu_cpp_logrec [00107360]
  0010b790 -> ramdisk_umount [00109710]
  0010b7b4 -> sys_tar_extract [001084d0]
  0010b7cc -> jiritsu_cpp_logrec [001072f8]
  0010b7e0 -> ramdisk_umount [00109710]
  0010b7f8 -> jiritsu_cpp_logrec [001072f8]
  0010b808 -> sys_file_remove [00108350]
  0010b820 -> jiritsu_cpp_logrec [001072f8]
  0010b830 -> sys_file_chk_exist [00108224]
  0010b838 -> sens_list_update [0010b150]
  0010b84c -> jiritsu_cpp_logrec [001072f8]
  0010b864 -> sys_file_remove [00108350]
  0010b874 -> sys_file_remove [00108350]

==================================================
FUNCTION: jiritsu_cpp_logrec
ENTRY: 001072f8
BODY: 001072f8 - 0010735f
THUNK: false

CALLERS:
  jiritsu_cpp_logrec [001072f8] at 0010675c
  jiritsu_init [001074f0] at 00107520
  jiritsu_init [001074f0] at 00107530
  jiritsu_init [001074f0] at 001075ac
  jiritsu_sus [001076a4] at 001076b8
  jiritsu_sus [001076a4] at 001076c8
  jiritsu_sus [001076a4] at 001076ec
  jiritsu_res [001076f8] at 00107724
  jiritsu_res [001076f8] at 00107734
  jiritsu_res [001076f8] at 0010777c
  sys_dir_create [00107908] at 00107930
  sys_rm_tree [00107b10] at 00107b5c
  sys_rm_tree [00107b10] at 00107c30
  sys_rm_tree [00107b10] at 00107c78
  sys_rm_tree [00107b10] at 00107cbc
  sys_file_create [00107d10] at 00107d6c
  mode_file_write [001080b8] at 00108168
  mode_file_read [00108178] at 00108214
  sys_dir_remove [001082e0] at 00108314
  sys_file_remove [00108350] at 00108384
  cmd_format [00108860] at 001088cc
  cmd_format [00108860] at 0010898c
  cmd_format [00108860] at 00108a70
  cmd_format [00108860] at 00108a9c
  cmd_format [00108860] at 00108af8
  cmd_start [00108b90] at 00108c04
  cmd_start [00108b90] at 00108c50
  cmd_start [00108b90] at 00108ca0
  cmd_start [00108b90] at 00108d08
  cmd_start [00108b90] at 00108d20
  cmd_start [00108b90] at 00108d48
  cmd_start [00108b90] at 00108d60
  cmd_start [00108b90] at 00108d78
  cmd_start [00108b90] at 00108d90
  cmd_start [00108b90] at 00108da8
  cmd_start [00108b90] at 00108dc0
  cmd_start [00108b90] at 00108dd8
  cmd_start [00108b90] at 00108df0
  cmd_start [00108b90] at 00108e08
  cmd_jiritsu_get_version [00109218] at 00109384
  cmd_factory [00109400] at 00109434
  cmd_factory [00109400] at 001094e4
  cmd_factory [00109400] at 00109520
  adj_cmd_get_file [00109bd8] at 00109d18
  adj_cmd_get_file [00109bd8] at 00109dbc
  adj_cmd_set_file2 [0010a744] at 0010aa0c
  adj_cmd_set_firm [0010b49c] at 0010b4fc
  adj_cmd_set_firm [0010b49c] at 0010b52c
  adj_cmd_set_firm [0010b49c] at 0010b560
  adj_cmd_set_firm [0010b49c] at 0010b5a0
  adj_cmd_set_firm [0010b49c] at 0010b640
  adj_cmd_set_firm [0010b49c] at 0010b7cc
  adj_cmd_set_firm [0010b49c] at 0010b7f8
  adj_cmd_set_firm [0010b49c] at 0010b820
  adj_cmd_set_firm [0010b49c] at 0010b84c
  adj_cmd_get_file_hash [0010ba60] at 0010bbbc
  cmd_high_capacity_get_file [0010bdf8] at 0010bf94
  init [0010c4c4] at 0010c5dc
  init [0010c4c4] at 0010c5f0
  exit [0010c604] at 0010c620
  exit [0010c604] at 0010c630
  exit [0010c604] at 0010c660
  exit [0010c604] at 0010c67c
  release [0010c6a0] at 0010c6dc
  jit_thread [0010c73c] at 0010c7b8
  jit_thread [0010c73c] at 0010c844
  jit_thread [0010c73c] at 0010c89c
  jit_thread [0010c73c] at 0010c9d0
  jit_thread [0010c73c] at 0010ca04
  jit_thread [0010c73c] at 0010ca54
  jit_thread [0010c73c] at 0010cac0
  jit_thread [0010c73c] at 0010cb0c
  jit_thread [0010c73c] at 0010cc28
  jit_thread [0010c73c] at 0010cce4
  jit_thread [0010c73c] at 0010ce8c
  jit_thread [0010c73c] at 0010cfc4
  jit_thread [0010c73c] at 0010d0c4
  jit_thread [0010c73c] at 0010d150
  run [0010d1c8] at 0010d1fc
  run [0010d1c8] at 0010d250
  stop [0010d2e8] at 0010d330
  stop [0010d2e8] at 0010d390
  sync_free_dmm_buffer [0010d73c] at 0010d7fc
  PhysToLogi [0010d940] at 0010da00
  sync_alloc_dmm_buffer [0010da38] at 0010dc2c

CALLEES:
  0010675c -> jiritsu_cpp_logrec [001072f8]
  00107338 -> jiritsu_logrec [0010d6a4]
  00107350 -> __stack_chk_fail [EXTERNAL:00000008]

==================================================
FUNCTION: ExecuteSenserCommand
ENTRY: 00112d74
BODY: 00112d74 - 00112f17
THUNK: false

CALLERS:
  ExecuteSenserCommand [00112d74] at 001067ec
  cmd_high_capacity_get_file [0010bdf8] at 0010bfac

CALLEES:
  001067ec -> ExecuteSenserCommand [00112d74]
  00112e08 -> getImInst [00107804]
  00112e28 -> dlsym [EXTERNAL:00000011]
  00112e30 -> dlerror [EXTERNAL:00000017]
  00112e3c -> strlen [EXTERNAL:00000006]
  00112e64 -> jiritsu_logrec [0010d6a4]
  00112ecc -> __stack_chk_fail [EXTERNAL:00000008]
  00112ee0 -> DebugCommand [00112c7c]

==================================================
FUNCTION: jiritsu_cppdump_logrec
ENTRY: 00107298
BODY: 00107298 - 001072f7
THUNK: false

CALLERS:
  jiritsu_cppdump_logrec [00107298] at 00106a2c
  sys_dir_create [00107908] at 00107950
  sys_rm_tree [00107b10] at 00107c50
  sys_rm_tree [00107b10] at 00107c98
  sys_file_create [00107d10] at 00107d8c
  mode_file_write [001080b8] at 00108100
  mode_file_read [00108178] at 001081bc
  sys_file_chk_exist [00108224] at 001082a8
  sys_dir_remove [001082e0] at 00108334
  sys_file_remove [00108350] at 001083a4
  cmd_format [00108860] at 00108b18
  cmd_start [00108b90] at 00108e28
  search_dir [00108f64] at 00109088
  cmd_jiritsu_get_version [00109218] at 001092ac
  cmd_jiritsu_get_version [00109218] at 00109300
  adj_cmd_set_file [001098b4] at 00109a54
  adj_cmd_set_file [001098b4] at 00109ae4
  adj_cmd_set_file [001098b4] at 00109b08
  adj_cmd_get_file [00109bd8] at 00109d54
  adj_cmd_get_file [00109bd8] at 00109ddc
  adj_cmd_get_file2 [0010a050] at 0010a2e8
  adj_cmd_get_file2 [0010a050] at 0010a388
  adj_cmd_set_file2 [0010a744] at 0010aaa4
  adj_cmd_set_file2 [0010a744] at 0010ab30
  adj_cmd_set_file2 [0010a744] at 0010ab54
  adj_cmd_compare_media [0010aea4] at 0010afb0
  adj_cmd_compare_media [0010aea4] at 0010b048
  adj_cmd_set_firm [0010b49c] at 0010b718
  adj_cmd_get_file_hash [0010ba60] at 0010bbf8
  adj_cmd_get_file_hash [0010ba60] at 0010bc88
  jit_thread [0010c73c] at 0010c958
  jit_thread [0010c73c] at 0010c97c
  jit_thread [0010c73c] at 0010cb80
  jit_thread [0010c73c] at 0010cbe4
  jit_thread [0010c73c] at 0010cc8c
  jit_thread [0010c73c] at 0010cd78
  jit_thread [0010c73c] at 0010cdd0
  jit_thread [0010c73c] at 0010ceec
  jit_thread [0010c73c] at 0010d078
  jit_thread [0010c73c] at 0010d12c

CALLEES:
  00106a2c -> jiritsu_cppdump_logrec [00107298]
  001072d0 -> jiritsu_logrec [0010d6a4]
  001072e8 -> __stack_chk_fail [EXTERNAL:00000008]

==================================================
FUNCTION: ~CImJiritsu
ENTRY: 0010c724
BODY: 0010c724 - 0010c73b
THUNK: false

CALLERS:
  ~CImJiritsu [0010c724] at 00106a3c
  jiritsu_exit [00107648] at 00107688

CALLEES:
  00106a3c -> ~CImJiritsu [0010c724]
  0010c730 -> release [0010c6a0]

==================================================
FUNCTION: CFileAccess
ENTRY: 001074a8
BODY: 001074a8 - 001074ef
THUNK: false

CALLERS:
  CFileAccess [001074a8] at 00106abc
  sys_file_create [00107d10] at 00107d44
  sys_file_create2 [00107df8] at 00107e74
  adj_cmd_get_file [00109bd8] at 00109c24
  adj_cmd_get_file2 [0010a050] at 0010a09c
  adj_cmd_get_file2 [0010a050] at 0010a22c
  adj_cmd_set_file2 [0010a744] at 0010a78c
  adj_cmd_compare_media [0010aea4] at 0010aee4
  adj_cmd_get_file_hash [0010ba60] at 0010baac
  mountInfoLoad [0010f9e0] at 0010fa18
  mountInfoSave [00110628] at 00110668
  copy [00110f58] at 00110fac
  copy [00110f58] at 00110fb4

CALLEES:
  00106abc -> CFileAccess [001074a8]
  001074d4 -> memset [EXTERNAL:00000014]
  001074ec -> memset [EXTERNAL:00000014]

==================================================
FUNCTION: adj_cmd_compare_media
ENTRY: 0010aea4
BODY: 0010aea4 - 0010b14f
THUNK: false

CALLERS:
  adj_cmd_compare_media [0010aea4] at 00106c3c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9c4

CALLEES:
  00106c3c -> adj_cmd_compare_media [0010aea4]
  0010aee4 -> CFileAccess [001074a8]
  0010aef8 -> sys_media_mount [0010abe0]
  0010af24 -> sys_file_chk_exist [00108224]
  0010af30 -> sys_file_remove [00108350]
  0010af4c -> close [0010f840]
  0010af68 -> __stack_chk_fail [EXTERNAL:00000008]
  0010af80 -> open [0010fe6c]
  0010af98 -> jiritsu_cpp_logrec [00107360]
  0010afb0 -> jiritsu_cppdump_logrec [00107298]
  0010afcc -> write [0011039c]
  0010afd8 -> fsync [0010f6d4]
  0010afe0 -> close [0010f840]
  0010affc -> jiritsu_cpp_logrec [00107360]
  0010b01c -> memset [EXTERNAL:00000014]
  0010b02c -> stat [00110d50]
  0010b048 -> jiritsu_cppdump_logrec [00107298]
  0010b06c -> jiritsu_cpp_logrec [00107360]
  0010b084 -> open [0010fe6c]
  0010b09c -> read [00110110]
  0010b0a8 -> fsync [0010f6d4]
  0010b0b0 -> close [0010f840]
  0010b0d8 -> memcmp [EXTERNAL:00000010]
  0010b0f0 -> jiritsu_cpp_logrec [00107360]

==================================================
FUNCTION: packet_set_process_req_raw_data
ENTRY: 00108f14
BODY: 00108f14 - 00108f47
THUNK: false

CALLERS:
  packet_set_process_req_raw_data [00108f14] at 00106cfc

CALLEES:
  00106cfc -> packet_set_process_req_raw_data [00108f14]

==================================================
FUNCTION: CImJiritsu
ENTRY: 0010c388
BODY: 0010c388 - 0010c3a7
THUNK: false

CALLERS:
  CImJiritsu [0010c388] at 00106fdc
  jiritsu_init [001074f0] at 00107608

CALLEES:
  00106fdc -> CImJiritsu [0010c388]

==================================================
FUNCTION: adj_cmd_get_file_list
ENTRY: 0010911c
BODY: 0010911c - 00109217
THUNK: false

CALLERS:
  adj_cmd_get_file_list [0010911c] at 0010702c
  cmd_high_capacity_get_file [0010bdf8] at 0010bf48

CALLEES:
  0010702c -> adj_cmd_get_file_list [0010911c]
  00109178 -> dmm_alloc [0010dd1c]
  00109198 -> memset [EXTERNAL:00000014]
  001091ac -> search_dir [00108f64]
  001091e4 -> __stack_chk_fail [EXTERNAL:00000008]

==================================================
FUNCTION: jiritsu_logrec
ENTRY: 0010d6a4
BODY: 0010d6a4 - 0010d6c7
THUNK: false

CALLERS:
  jiritsu_logrec [0010d6a4] at 0010703c
  jiritsu_cppdump_logrec [00107298] at 001072d0
  jiritsu_cpp_logrec [001072f8] at 00107338
  jiritsu_cpp_logrec [00107360] at 001073ac
  DebugCommand [00112c7c] at 00112cd0
  ExecuteSenserCommand [00112d74] at 00112e64

CALLEES:
  0010703c -> jiritsu_logrec [0010d6a4]
  0010d6b4 -> instance [0010d698]
  0010d6c4 -> write [0010d424]

==================================================
FUNCTION: jiritsu_init
ENTRY: 001074f0
BODY: 001074f0 - 00107647
THUNK: false

CALLERS:
  [no direct callers found]

CALLEES:
  00107520 -> jiritsu_cpp_logrec [001072f8]
  00107530 -> jiritsu_cpp_logrec [001072f8]
  00107550 -> osal_reg_sync_msg_queue_cb [EXTERNAL:0000007f]
  00107564 -> memset [EXTERNAL:00000014]
  00107578 -> FUN_00107154 [00107154]
  00107598 -> FUN_00113148 [00113148]
  001075ac -> jiritsu_cpp_logrec [001072f8]
  001075c8 -> __stack_chk_fail [EXTERNAL:00000008]
  001075e8 -> jiritsu_cpp_logrec [00107360]
  00107600 -> operator.new [EXTERNAL:00000028]
  00107608 -> CImJiritsu [0010c388]
  00107614 -> init [0010c4c4]

==================================================
FUNCTION: jiritsu_exit
ENTRY: 00107648
BODY: 00107648 - 001076a3
THUNK: false

CALLERS:
  [no direct callers found]

CALLEES:
  0010766c -> osal_unreg_msg_queue_cb [EXTERNAL:00000078]
  00107678 -> exit [0010c604]
  00107688 -> ~CImJiritsu [0010c724]
  00107690 -> operator.delete [EXTERNAL:00000026]

==================================================
FUNCTION: jiritsu_sus
ENTRY: 001076a4
BODY: 001076a4 - 001076f7
THUNK: false

CALLERS:
  [no direct callers found]

CALLEES:
  001076b8 -> jiritsu_cpp_logrec [001072f8]
  001076c8 -> jiritsu_cpp_logrec [001072f8]
  001076d8 -> sus [0010c3a8]
  001076ec -> jiritsu_cpp_logrec [001072f8]

==================================================
FUNCTION: jiritsu_res
ENTRY: 001076f8
BODY: 001076f8 - 001077e3
THUNK: false

CALLERS:
  [no direct callers found]

CALLEES:
  00107724 -> jiritsu_cpp_logrec [001072f8]
  00107734 -> jiritsu_cpp_logrec [001072f8]
  00107748 -> FUN_00107154 [00107154]
  00107768 -> FUN_00113148 [00113148]
  0010777c -> jiritsu_cpp_logrec [001072f8]
  00107798 -> __stack_chk_fail [EXTERNAL:00000008]
  001077b8 -> jiritsu_cpp_logrec [00107360]
  001077c8 -> res [0010c3b4]

==================================================
FUNCTION: jiritsu_inact
ENTRY: 001077e4
BODY: 001077e4 - 001077e7
THUNK: false

CALLERS:
  [no direct callers found]

CALLEES:
  [no direct calls found]

==================================================
FUNCTION: jiritsu_act
ENTRY: 001077e8
BODY: 001077e8 - 001077eb
THUNK: false

CALLERS:
  [no direct callers found]

CALLEES:
  [no direct calls found]

==================================================
FUNCTION: jiritsu_thread
ENTRY: 001077ec
BODY: 001077ec - 00107803
THUNK: false

CALLERS:
  [no direct callers found]

CALLEES:
  001077fc -> jit_thread [0010c73c]

==================================================
FUNCTION: ~FileAccessException
ENTRY: 0010f534
BODY: 0010f534 - 0010f557
THUNK: false

CALLERS:
  [no direct callers found]

CALLEES:
  0010f544 -> ~FileAccessException [0010f520]
  0010f554 -> operator.delete [EXTERNAL:00000026]

==================================================
CALLER CHAINS

CALLER CHAIN FOR cmd_high_capacity_send_file
----------------------------------------------
LEVEL 1:
  cmd_high_capacity_send_file [0010b8ac] at 001068dc

CALLER CHAIN FOR cmd_high_capacity_get_file
----------------------------------------------
LEVEL 1:
  cmd_high_capacity_get_file [0010bdf8] at 001060dc

CALLER CHAIN FOR adj_cmd_set_file_path
----------------------------------------------
LEVEL 1:
  adj_cmd_set_file_path [00109570] at 0010660c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9d4
LEVEL 2:
  cmd_high_capacity_send_file [0010b8ac] at 001068dc

CALLER CHAIN FOR adj_cmd_set_file
----------------------------------------------
LEVEL 1:
  adj_cmd_set_file [001098b4] at 00106b0c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9b8
LEVEL 2:
  cmd_high_capacity_send_file [0010b8ac] at 001068dc

CALLER CHAIN FOR adj_cmd_set_file2
----------------------------------------------
LEVEL 1:
  adj_cmd_set_file2 [0010a744] at 0010659c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9e4
LEVEL 2:
  cmd_high_capacity_send_file [0010b8ac] at 001068dc

CALLER CHAIN FOR adj_cmd_get_file
----------------------------------------------
LEVEL 1:
  adj_cmd_get_file [00109bd8] at 00106f2c
  cmd_high_capacity_get_file [0010bdf8] at 0010bef4
LEVEL 2:
  cmd_high_capacity_get_file [0010bdf8] at 001060dc

CALLER CHAIN FOR adj_cmd_get_file2
----------------------------------------------
LEVEL 1:
  adj_cmd_get_file2 [0010a050] at 001061dc
  cmd_high_capacity_get_file [0010bdf8] at 0010bf80
LEVEL 2:
  cmd_high_capacity_get_file [0010bdf8] at 001060dc

CALLER CHAIN FOR adj_cmd_get_file_hash
----------------------------------------------
LEVEL 1:
  adj_cmd_get_file_hash [0010ba60] at 0010655c
  cmd_high_capacity_get_file [0010bdf8] at 0010bf64
LEVEL 2:
  cmd_high_capacity_get_file [0010bdf8] at 001060dc

CALLER CHAIN FOR get_access_filename
----------------------------------------------
LEVEL 1:
  get_access_filename [00109f14] at 00106e3c
  adj_cmd_get_file2 [0010a050] at 0010a128
  cmd_file_delete2 [0010a4ac] at 0010a514
  adj_cmd_set_file2 [0010a744] at 0010a858
LEVEL 2:
  adj_cmd_get_file2 [0010a050] at 001061dc
  cmd_high_capacity_get_file [0010bdf8] at 0010bf80
  cmd_file_delete2 [0010a4ac] at 0010679c
  adj_cmd_set_file2 [0010a744] at 0010659c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9e4
LEVEL 3:
  cmd_high_capacity_get_file [0010bdf8] at 001060dc
  cmd_high_capacity_send_file [0010b8ac] at 001068dc

CALLER CHAIN FOR get_jiritsu_area_filename
----------------------------------------------
LEVEL 1:
  get_jiritsu_area_filename [00109798] at 001064dc
  cmd_file_delete [00109838] at 00109878
  adj_cmd_set_file [001098b4] at 00109924
  adj_cmd_get_file [00109bd8] at 00109c8c
  adj_cmd_get_file_hash [0010ba60] at 0010bb14
LEVEL 2:
  cmd_file_delete [00109838] at 001065fc
  adj_cmd_set_file [001098b4] at 00106b0c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9b8
  adj_cmd_get_file [00109bd8] at 00106f2c
  cmd_high_capacity_get_file [0010bdf8] at 0010bef4
  adj_cmd_get_file_hash [0010ba60] at 0010655c
  cmd_high_capacity_get_file [0010bdf8] at 0010bf64
LEVEL 3:
  cmd_high_capacity_send_file [0010b8ac] at 001068dc
  cmd_high_capacity_get_file [0010bdf8] at 001060dc

CALLER CHAIN FOR jit_thread
----------------------------------------------
LEVEL 1:
  jit_thread [0010c73c] at 001061ec
  jiritsu_thread [001077ec] at 001077fc
LEVEL 2:

CALLER CHAIN FOR req
----------------------------------------------
LEVEL 1:
  req [0010c3d8] at 00106b5c
  init [0010c4c4] at 0010c5c8
  exit [0010c604] at 0010c650
  jit_thread [0010c73c] at 0010ce78
  jit_thread [0010c73c] at 0010cfa4
  run [0010d1c8] at 0010d23c
  run [0010d1c8] at 0010d2d4
  stop [0010d2e8] at 0010d31c
LEVEL 2:
  init [0010c4c4] at 00106d3c
  jiritsu_init [001074f0] at 00107614
  cmd_start [00108b90] at 00108c6c
  exit [0010c604] at 001060fc
  jiritsu_exit [00107648] at 00107678
  jit_thread [0010c73c] at 001061ec
  jiritsu_thread [001077ec] at 001077fc
  run [0010d1c8] at 0010666c
  cmd_start [00108b90] at 00108e3c
  stop [0010d2e8] at 0010656c
  cmd_format [00108860] at 00108970
LEVEL 3:
  cmd_start [00108b90] at 001063ac
  cmd_format [00108860] at 00106f6c

CALLER CHAIN FOR ramdisk_mount
----------------------------------------------
LEVEL 1:
  ramdisk_mount [00109698] at 00106b6c
  adj_cmd_set_firm [0010b49c] at 0010b6b8
  jit_thread [0010c73c] at 0010caac
LEVEL 2:
  adj_cmd_set_firm [0010b49c] at 0010648c
  cmd_high_capacity_send_file [0010b8ac] at 0010b97c
  jit_thread [0010c73c] at 001061ec
  jiritsu_thread [001077ec] at 001077fc
LEVEL 3:
  cmd_high_capacity_send_file [0010b8ac] at 001068dc

CALLER CHAIN FOR ramdisk_umount
----------------------------------------------
LEVEL 1:
  ramdisk_umount [00109710] at 001068cc
  adj_cmd_set_firm [0010b49c] at 0010b724
  adj_cmd_set_firm [0010b49c] at 0010b790
  adj_cmd_set_firm [0010b49c] at 0010b7e0
  release [0010c6a0] at 0010c714
LEVEL 2:
  adj_cmd_set_firm [0010b49c] at 0010648c
  cmd_high_capacity_send_file [0010b8ac] at 0010b97c
  release [0010c6a0] at 0010663c
  ~CImJiritsu [0010c724] at 0010c730
  jit_thread [0010c73c] at 0010c990
  jit_thread [0010c73c] at 0010d158
LEVEL 3:
  cmd_high_capacity_send_file [0010b8ac] at 001068dc
  ~CImJiritsu [0010c724] at 00106a3c
  jiritsu_exit [00107648] at 00107688
  jit_thread [0010c73c] at 001061ec
  jiritsu_thread [001077ec] at 001077fc
LEVEL 4:

CALLER CHAIN FOR ~FileAccessException
----------------------------------------------
LEVEL 1:
  ~FileAccessException [0010f520] at 0010607c
  ~FileAccessException [0010f534] at 0010f544
LEVEL 2:

CALLER CHAIN FOR jiritsu_cpp_logrec
----------------------------------------------
LEVEL 1:
  jiritsu_cpp_logrec [00107360] at 0010615c
  jiritsu_init [001074f0] at 001075e8
  jiritsu_res [001076f8] at 001077b8
  sys_file_chk_exist [00108224] at 00108288
  sys_tar_process [001083c0] at 0010847c
  sys_set_timeofday [001084ec] at 001085a4
  cmd_format [00108860] at 00108930
  cmd_format [00108860] at 00108b5c
  cmd_jiritsu_get_version [00109218] at 001092e8
  cmd_jiritsu_get_version [00109218] at 0010933c
  cmd_jiritsu_get_version [00109218] at 001093a8
  adj_cmd_set_file_path [00109570] at 001095ac
  ramdisk_mount [00109698] at 001096f8
  ramdisk_umount [00109710] at 0010975c
  adj_cmd_set_file [001098b4] at 001099b4
  adj_cmd_set_file [001098b4] at 00109a34
  adj_cmd_set_file [001098b4] at 00109aa4
  adj_cmd_get_file [00109bd8] at 00109e44
  adj_cmd_get_file2 [0010a050] at 0010a368
  adj_cmd_get_file2 [0010a050] at 0010a3f0
  adj_cmd_set_file2 [0010a744] at 0010a9ec
  adj_cmd_set_file2 [0010a744] at 0010aa84
  adj_cmd_set_file2 [0010a744] at 0010ab00
  adj_cmd_compare_media [0010aea4] at 0010af98
  adj_cmd_compare_media [0010aea4] at 0010affc
  adj_cmd_compare_media [0010aea4] at 0010b06c
  adj_cmd_compare_media [0010aea4] at 0010b0f0
  adj_cmd_set_firm [0010b49c] at 0010b6fc
  adj_cmd_set_firm [0010b49c] at 0010b76c
  adj_cmd_set_firm [0010b49c] at 0010b780
  adj_cmd_get_file_hash [0010ba60] at 0010bc68
  adj_cmd_get_file_hash [0010ba60] at 0010bce8
  init [0010c4c4] at 0010c50c
  jit_thread [0010c73c] at 0010c7cc
  jit_thread [0010c73c] at 0010c7f8
  jit_thread [0010c73c] at 0010c820
  sync_free_dmm_buffer [0010d73c] at 0010d870
  sync_free_dmm_buffer [0010d73c] at 0010d8c0
  sync_alloc_dmm_buffer [0010da38] at 0010dab4
  sync_alloc_dmm_buffer [0010da38] at 0010dbb0
  sync_alloc_dmm_buffer [0010da38] at 0010dbf0
LEVEL 2:
  sys_file_chk_exist [00108224] at 0010617c
  sys_dir_remove [001082e0] at 001082f0
  sys_file_remove [00108350] at 00108360
  cmd_mode [00108610] at 00108690
  ramdisk_umount [00109710] at 00109724
  adj_cmd_set_file [001098b4] at 00109974
  adj_cmd_set_file2 [0010a744] at 0010a9a0
  cmd_mount [0010adb8] at 0010adfc
  adj_cmd_compare_media [0010aea4] at 0010af24
  adj_cmd_set_firm [0010b49c] at 0010b514
  adj_cmd_set_firm [0010b49c] at 0010b830
  jit_thread [0010c73c] at 0010c99c
  jit_thread [0010c73c] at 0010c9ac
  sys_tar_process [001083c0] at 001069fc
  sys_tar_extract [001084d0] at 001084d8
  sys_tar_compress [001084dc] at 001084e8
  sys_set_timeofday [001084ec] at 0010682c
  cmd_debug [00108e60] at 00108e88
  cmd_format [00108860] at 00106f6c
  cmd_jiritsu_get_version [00109218] at 0010647c
  adj_cmd_set_file_path [00109570] at 0010660c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9d4
  ramdisk_mount [00109698] at 00106b6c
  adj_cmd_set_firm [0010b49c] at 0010b6b8
  jit_thread [0010c73c] at 0010caac
  ramdisk_umount [00109710] at 001068cc
  adj_cmd_set_firm [0010b49c] at 0010b724
  adj_cmd_set_firm [0010b49c] at 0010b790
  adj_cmd_set_firm [0010b49c] at 0010b7e0
  release [0010c6a0] at 0010c714
  adj_cmd_set_file [001098b4] at 00106b0c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9b8
  adj_cmd_get_file [00109bd8] at 00106f2c
  cmd_high_capacity_get_file [0010bdf8] at 0010bef4
  adj_cmd_get_file2 [0010a050] at 001061dc
  cmd_high_capacity_get_file [0010bdf8] at 0010bf80
  adj_cmd_set_file2 [0010a744] at 0010659c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9e4
  adj_cmd_compare_media [0010aea4] at 00106c3c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9c4
  adj_cmd_set_firm [0010b49c] at 0010648c
  cmd_high_capacity_send_file [0010b8ac] at 0010b97c
  adj_cmd_get_file_hash [0010ba60] at 0010655c
  cmd_high_capacity_get_file [0010bdf8] at 0010bf64
  init [0010c4c4] at 00106d3c
  jiritsu_init [001074f0] at 00107614
  cmd_start [00108b90] at 00108c6c
  jit_thread [0010c73c] at 001061ec
  jiritsu_thread [001077ec] at 001077fc
  sync_free_dmm_buffer [0010d73c] at 00106b1c
  dmm_free [0010d8fc] at 0010d90c
  sync_alloc_dmm_buffer [0010da38] at 0010dae8
  sync_alloc_dmm_buffer [0010da38] at 00106f8c
  dmm_alloc [0010dd1c] at 0010dd54
LEVEL 3:
  sys_dir_remove [001082e0] at 00106f5c
  ramdisk_umount [00109710] at 00109780
  sys_file_remove [00108350] at 0010690c
  cmd_mode [00108610] at 00108758
  cmd_file_delete [00109838] at 00109884
  cmd_mount [0010adb8] at 0010ae68
  adj_cmd_compare_media [0010aea4] at 0010af30
  adj_cmd_set_firm [0010b49c] at 0010b808
  adj_cmd_set_firm [0010b49c] at 0010b864
  adj_cmd_set_firm [0010b49c] at 0010b874
  jit_thread [0010c73c] at 0010ca2c
  jit_thread [0010c73c] at 0010ca3c
  cmd_mode [00108610] at 0010672c
  cmd_mount [0010adb8] at 00106d9c
  sys_tar_extract [001084d0] at 0010687c
  adj_cmd_set_firm [0010b49c] at 0010b7b4
  jit_thread [0010c73c] at 0010c9f0
  sys_tar_compress [001084dc] at 0010601c
  adj_cmd_set_firm [0010b49c] at 0010b588
  cmd_debug [00108e60] at 0010636c
  cmd_high_capacity_send_file [0010b8ac] at 001068dc
  release [0010c6a0] at 0010663c
  ~CImJiritsu [0010c724] at 0010c730
  jit_thread [0010c73c] at 0010c990
  jit_thread [0010c73c] at 0010d158
  cmd_high_capacity_get_file [0010bdf8] at 001060dc
  cmd_start [00108b90] at 001063ac
  dmm_free [0010d8fc] at 00106b3c
  cmd_high_capacity_send_file [0010b8ac] at 0010b988
  cmd_high_capacity_get_file [0010bdf8] at 0010bf08
  cmd_high_capacity_get_file [0010bdf8] at 0010bfbc
  ~DmmMgr [0010d920] at 0010d930
  dmm_alloc [0010dd1c] at 001067cc
  adj_cmd_get_file_list [0010911c] at 00109178
  adj_cmd_set_file_path [00109570] at 001095d4
  adj_cmd_set_file [001098b4] at 001099e0
  adj_cmd_get_file [00109bd8] at 00109d8c
  adj_cmd_get_file2 [0010a050] at 0010a184
  adj_cmd_get_file2 [0010a050] at 0010a324
  adj_cmd_set_file2 [0010a744] at 0010a888
  adj_cmd_set_file2 [0010a744] at 0010aa30
  adj_cmd_set_firm [0010b49c] at 0010b628
  adj_cmd_get_file_hash [0010ba60] at 0010bc24
  DmmMgr [0010dd88] at 0010dda0
LEVEL 4:
  cmd_file_delete [00109838] at 001065fc
  ~CImJiritsu [0010c724] at 00106a3c
  jiritsu_exit [00107648] at 00107688
  ~DmmMgr [0010d920] at 00106c1c
  cmd_high_capacity_send_file [0010b8ac] at 0010b8f4
  cmd_high_capacity_send_file [0010b8ac] at 0010b99c
  cmd_high_capacity_get_file [0010bdf8] at 0010be38
  cmd_high_capacity_get_file [0010bdf8] at 0010bf1c
  cmd_high_capacity_get_file [0010bdf8] at 0010bfd0
  adj_cmd_get_file_list [0010911c] at 0010702c
  cmd_high_capacity_get_file [0010bdf8] at 0010bf48
  DmmMgr [0010dd88] at 0010606c
  cmd_high_capacity_send_file [0010b8ac] at 0010b920
  cmd_high_capacity_get_file [0010bdf8] at 0010be60
  cmd_high_capacity_get_file [0010bdf8] at 0010be88

CALLER CHAIN FOR sys_file_copy
----------------------------------------------
LEVEL 1:
  sys_file_copy [001079c8] at 0010632c
  jit_thread [0010c73c] at 0010caf8
LEVEL 2:
  jit_thread [0010c73c] at 001061ec
  jiritsu_thread [001077ec] at 001077fc
LEVEL 3:

CALLER CHAIN FOR cmd_jiritsu_get_version
----------------------------------------------
LEVEL 1:
  cmd_jiritsu_get_version [00109218] at 0010647c

CALLER CHAIN FOR adj_cmd_set_firm
----------------------------------------------
LEVEL 1:
  adj_cmd_set_firm [0010b49c] at 0010648c
  cmd_high_capacity_send_file [0010b8ac] at 0010b97c
LEVEL 2:
  cmd_high_capacity_send_file [0010b8ac] at 001068dc

CALLER CHAIN FOR jiritsu_cpp_logrec
----------------------------------------------
LEVEL 1:
  jiritsu_cpp_logrec [001072f8] at 0010675c
  jiritsu_init [001074f0] at 00107520
  jiritsu_init [001074f0] at 00107530
  jiritsu_init [001074f0] at 001075ac
  jiritsu_sus [001076a4] at 001076b8
  jiritsu_sus [001076a4] at 001076c8
  jiritsu_sus [001076a4] at 001076ec
  jiritsu_res [001076f8] at 00107724
  jiritsu_res [001076f8] at 00107734
  jiritsu_res [001076f8] at 0010777c
  sys_dir_create [00107908] at 00107930
  sys_rm_tree [00107b10] at 00107b5c
  sys_rm_tree [00107b10] at 00107c30
  sys_rm_tree [00107b10] at 00107c78
  sys_rm_tree [00107b10] at 00107cbc
  sys_file_create [00107d10] at 00107d6c
  mode_file_write [001080b8] at 00108168
  mode_file_read [00108178] at 00108214
  sys_dir_remove [001082e0] at 00108314
  sys_file_remove [00108350] at 00108384
  cmd_format [00108860] at 001088cc
  cmd_format [00108860] at 0010898c
  cmd_format [00108860] at 00108a70
  cmd_format [00108860] at 00108a9c
  cmd_format [00108860] at 00108af8
  cmd_start [00108b90] at 00108c04
  cmd_start [00108b90] at 00108c50
  cmd_start [00108b90] at 00108ca0
  cmd_start [00108b90] at 00108d08
  cmd_start [00108b90] at 00108d20
  cmd_start [00108b90] at 00108d48
  cmd_start [00108b90] at 00108d60
  cmd_start [00108b90] at 00108d78
  cmd_start [00108b90] at 00108d90
  cmd_start [00108b90] at 00108da8
  cmd_start [00108b90] at 00108dc0
  cmd_start [00108b90] at 00108dd8
  cmd_start [00108b90] at 00108df0
  cmd_start [00108b90] at 00108e08
  cmd_jiritsu_get_version [00109218] at 00109384
  cmd_factory [00109400] at 00109434
  cmd_factory [00109400] at 001094e4
  cmd_factory [00109400] at 00109520
  adj_cmd_get_file [00109bd8] at 00109d18
  adj_cmd_get_file [00109bd8] at 00109dbc
  adj_cmd_set_file2 [0010a744] at 0010aa0c
  adj_cmd_set_firm [0010b49c] at 0010b4fc
  adj_cmd_set_firm [0010b49c] at 0010b52c
  adj_cmd_set_firm [0010b49c] at 0010b560
  adj_cmd_set_firm [0010b49c] at 0010b5a0
  adj_cmd_set_firm [0010b49c] at 0010b640
  adj_cmd_set_firm [0010b49c] at 0010b7cc
  adj_cmd_set_firm [0010b49c] at 0010b7f8
  adj_cmd_set_firm [0010b49c] at 0010b820
  adj_cmd_set_firm [0010b49c] at 0010b84c
  adj_cmd_get_file_hash [0010ba60] at 0010bbbc
  cmd_high_capacity_get_file [0010bdf8] at 0010bf94
  init [0010c4c4] at 0010c5dc
  init [0010c4c4] at 0010c5f0
  exit [0010c604] at 0010c620
  exit [0010c604] at 0010c630
  exit [0010c604] at 0010c660
  exit [0010c604] at 0010c67c
  release [0010c6a0] at 0010c6dc
  jit_thread [0010c73c] at 0010c7b8
  jit_thread [0010c73c] at 0010c844
  jit_thread [0010c73c] at 0010c89c
  jit_thread [0010c73c] at 0010c9d0
  jit_thread [0010c73c] at 0010ca04
  jit_thread [0010c73c] at 0010ca54
  jit_thread [0010c73c] at 0010cac0
  jit_thread [0010c73c] at 0010cb0c
  jit_thread [0010c73c] at 0010cc28
  jit_thread [0010c73c] at 0010cce4
  jit_thread [0010c73c] at 0010ce8c
  jit_thread [0010c73c] at 0010cfc4
  jit_thread [0010c73c] at 0010d0c4
  jit_thread [0010c73c] at 0010d150
  run [0010d1c8] at 0010d1fc
  run [0010d1c8] at 0010d250
  stop [0010d2e8] at 0010d330
  stop [0010d2e8] at 0010d390
  sync_free_dmm_buffer [0010d73c] at 0010d7fc
  PhysToLogi [0010d940] at 0010da00
  sync_alloc_dmm_buffer [0010da38] at 0010dc2c
LEVEL 2:
  sys_dir_create [00107908] at 0010670c
  ramdisk_mount [00109698] at 001096c0
  cmd_mount [0010adb8] at 0010ae24
  sys_rm_tree [00107b10] at 0010671c
  sys_rm_tree [00107b10] at 00107c04
  cmd_format [00108860] at 0010890c
  mode_file_write [001080b8] at 001061bc
  cmd_mode [00108610] at 001087cc
  mode_file_read [00108178] at 0010610c
  cmd_mode [00108610] at 001086a4
  cmd_start [00108b90] at 00108bd8
  sys_dir_remove [001082e0] at 00106f5c
  ramdisk_umount [00109710] at 00109780
  sys_file_remove [00108350] at 0010690c
  cmd_mode [00108610] at 00108758
  cmd_file_delete [00109838] at 00109884
  cmd_mount [0010adb8] at 0010ae68
  adj_cmd_compare_media [0010aea4] at 0010af30
  adj_cmd_set_firm [0010b49c] at 0010b808
  adj_cmd_set_firm [0010b49c] at 0010b864
  adj_cmd_set_firm [0010b49c] at 0010b874
  jit_thread [0010c73c] at 0010ca2c
  jit_thread [0010c73c] at 0010ca3c
  cmd_format [00108860] at 00106f6c
  cmd_start [00108b90] at 001063ac
  cmd_jiritsu_get_version [00109218] at 0010647c
  cmd_factory [00109400] at 00106dac
  adj_cmd_get_file [00109bd8] at 00106f2c
  cmd_high_capacity_get_file [0010bdf8] at 0010bef4
  adj_cmd_set_file2 [0010a744] at 0010659c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9e4
  adj_cmd_set_firm [0010b49c] at 0010648c
  cmd_high_capacity_send_file [0010b8ac] at 0010b97c
  adj_cmd_get_file_hash [0010ba60] at 0010655c
  cmd_high_capacity_get_file [0010bdf8] at 0010bf64
  cmd_high_capacity_get_file [0010bdf8] at 001060dc
  init [0010c4c4] at 00106d3c
  jiritsu_init [001074f0] at 00107614
  cmd_start [00108b90] at 00108c6c
  exit [0010c604] at 001060fc
  jiritsu_exit [00107648] at 00107678
  release [0010c6a0] at 0010663c
  ~CImJiritsu [0010c724] at 0010c730
  jit_thread [0010c73c] at 0010c990
  jit_thread [0010c73c] at 0010d158
  jit_thread [0010c73c] at 001061ec
  jiritsu_thread [001077ec] at 001077fc
  run [0010d1c8] at 0010666c
  cmd_start [00108b90] at 00108e3c
  stop [0010d2e8] at 0010656c
  cmd_format [00108860] at 00108970
  sync_free_dmm_buffer [0010d73c] at 00106b1c
  dmm_free [0010d8fc] at 0010d90c
  sync_alloc_dmm_buffer [0010da38] at 0010dae8
  PhysToLogi [0010d940] at 00106a1c
  sync_alloc_dmm_buffer [0010da38] at 0010dcac
  sync_alloc_dmm_buffer [0010da38] at 00106f8c
  dmm_alloc [0010dd1c] at 0010dd54
LEVEL 3:
  ramdisk_mount [00109698] at 00106b6c
  adj_cmd_set_firm [0010b49c] at 0010b6b8
  jit_thread [0010c73c] at 0010caac
  cmd_mount [0010adb8] at 00106d9c
  cmd_mode [00108610] at 0010672c
  ramdisk_umount [00109710] at 001068cc
  adj_cmd_set_firm [0010b49c] at 0010b724
  adj_cmd_set_firm [0010b49c] at 0010b790
  adj_cmd_set_firm [0010b49c] at 0010b7e0
  release [0010c6a0] at 0010c714
  cmd_file_delete [00109838] at 001065fc
  adj_cmd_compare_media [0010aea4] at 00106c3c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9c4
  cmd_high_capacity_send_file [0010b8ac] at 001068dc
  ~CImJiritsu [0010c724] at 00106a3c
  jiritsu_exit [00107648] at 00107688
  dmm_free [0010d8fc] at 00106b3c
  cmd_high_capacity_send_file [0010b8ac] at 0010b988
  cmd_high_capacity_get_file [0010bdf8] at 0010bf08
  cmd_high_capacity_get_file [0010bdf8] at 0010bfbc
  ~DmmMgr [0010d920] at 0010d930
  dmm_alloc [0010dd1c] at 001067cc
  adj_cmd_get_file_list [0010911c] at 00109178
  adj_cmd_set_file_path [00109570] at 001095d4
  adj_cmd_set_file [001098b4] at 001099e0
  adj_cmd_get_file [00109bd8] at 00109d8c
  adj_cmd_get_file2 [0010a050] at 0010a184
  adj_cmd_get_file2 [0010a050] at 0010a324
  adj_cmd_set_file2 [0010a744] at 0010a888
  adj_cmd_set_file2 [0010a744] at 0010aa30
  adj_cmd_set_firm [0010b49c] at 0010b628
  adj_cmd_get_file_hash [0010ba60] at 0010bc24
  DmmMgr [0010dd88] at 0010dda0
LEVEL 4:
  ~DmmMgr [0010d920] at 00106c1c
  cmd_high_capacity_send_file [0010b8ac] at 0010b8f4
  cmd_high_capacity_send_file [0010b8ac] at 0010b99c
  cmd_high_capacity_get_file [0010bdf8] at 0010be38
  cmd_high_capacity_get_file [0010bdf8] at 0010bf1c
  cmd_high_capacity_get_file [0010bdf8] at 0010bfd0
  adj_cmd_get_file_list [0010911c] at 0010702c
  cmd_high_capacity_get_file [0010bdf8] at 0010bf48
  adj_cmd_set_file_path [00109570] at 0010660c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9d4
  adj_cmd_set_file [001098b4] at 00106b0c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9b8
  adj_cmd_get_file2 [0010a050] at 001061dc
  cmd_high_capacity_get_file [0010bdf8] at 0010bf80
  DmmMgr [0010dd88] at 0010606c
  cmd_high_capacity_send_file [0010b8ac] at 0010b920
  cmd_high_capacity_get_file [0010bdf8] at 0010be60
  cmd_high_capacity_get_file [0010bdf8] at 0010be88

CALLER CHAIN FOR ExecuteSenserCommand
----------------------------------------------
LEVEL 1:
  ExecuteSenserCommand [00112d74] at 001067ec
  cmd_high_capacity_get_file [0010bdf8] at 0010bfac
LEVEL 2:
  cmd_high_capacity_get_file [0010bdf8] at 001060dc

CALLER CHAIN FOR jiritsu_cppdump_logrec
----------------------------------------------
LEVEL 1:
  jiritsu_cppdump_logrec [00107298] at 00106a2c
  sys_dir_create [00107908] at 00107950
  sys_rm_tree [00107b10] at 00107c50
  sys_rm_tree [00107b10] at 00107c98
  sys_file_create [00107d10] at 00107d8c
  mode_file_write [001080b8] at 00108100
  mode_file_read [00108178] at 001081bc
  sys_file_chk_exist [00108224] at 001082a8
  sys_dir_remove [001082e0] at 00108334
  sys_file_remove [00108350] at 001083a4
  cmd_format [00108860] at 00108b18
  cmd_start [00108b90] at 00108e28
  search_dir [00108f64] at 00109088
  cmd_jiritsu_get_version [00109218] at 001092ac
  cmd_jiritsu_get_version [00109218] at 00109300
  adj_cmd_set_file [001098b4] at 00109a54
  adj_cmd_set_file [001098b4] at 00109ae4
  adj_cmd_set_file [001098b4] at 00109b08
  adj_cmd_get_file [00109bd8] at 00109d54
  adj_cmd_get_file [00109bd8] at 00109ddc
  adj_cmd_get_file2 [0010a050] at 0010a2e8
  adj_cmd_get_file2 [0010a050] at 0010a388
  adj_cmd_set_file2 [0010a744] at 0010aaa4
  adj_cmd_set_file2 [0010a744] at 0010ab30
  adj_cmd_set_file2 [0010a744] at 0010ab54
  adj_cmd_compare_media [0010aea4] at 0010afb0
  adj_cmd_compare_media [0010aea4] at 0010b048
  adj_cmd_set_firm [0010b49c] at 0010b718
  adj_cmd_get_file_hash [0010ba60] at 0010bbf8
  adj_cmd_get_file_hash [0010ba60] at 0010bc88
  jit_thread [0010c73c] at 0010c958
  jit_thread [0010c73c] at 0010c97c
  jit_thread [0010c73c] at 0010cb80
  jit_thread [0010c73c] at 0010cbe4
  jit_thread [0010c73c] at 0010cc8c
  jit_thread [0010c73c] at 0010cd78
  jit_thread [0010c73c] at 0010cdd0
  jit_thread [0010c73c] at 0010ceec
  jit_thread [0010c73c] at 0010d078
  jit_thread [0010c73c] at 0010d12c
LEVEL 2:
  sys_dir_create [00107908] at 0010670c
  ramdisk_mount [00109698] at 001096c0
  cmd_mount [0010adb8] at 0010ae24
  sys_rm_tree [00107b10] at 0010671c
  sys_rm_tree [00107b10] at 00107c04
  cmd_format [00108860] at 0010890c
  mode_file_write [001080b8] at 001061bc
  cmd_mode [00108610] at 001087cc
  mode_file_read [00108178] at 0010610c
  cmd_mode [00108610] at 001086a4
  cmd_start [00108b90] at 00108bd8
  sys_file_chk_exist [00108224] at 0010617c
  sys_dir_remove [001082e0] at 001082f0
  sys_file_remove [00108350] at 00108360
  cmd_mode [00108610] at 00108690
  ramdisk_umount [00109710] at 00109724
  adj_cmd_set_file [001098b4] at 00109974
  adj_cmd_set_file2 [0010a744] at 0010a9a0
  cmd_mount [0010adb8] at 0010adfc
  adj_cmd_compare_media [0010aea4] at 0010af24
  adj_cmd_set_firm [0010b49c] at 0010b514
  adj_cmd_set_firm [0010b49c] at 0010b830
  jit_thread [0010c73c] at 0010c99c
  jit_thread [0010c73c] at 0010c9ac
  sys_dir_remove [001082e0] at 00106f5c
  ramdisk_umount [00109710] at 00109780
  sys_file_remove [00108350] at 0010690c
  cmd_mode [00108610] at 00108758
  cmd_file_delete [00109838] at 00109884
  cmd_mount [0010adb8] at 0010ae68
  adj_cmd_compare_media [0010aea4] at 0010af30
  adj_cmd_set_firm [0010b49c] at 0010b808
  adj_cmd_set_firm [0010b49c] at 0010b864
  adj_cmd_set_firm [0010b49c] at 0010b874
  jit_thread [0010c73c] at 0010ca2c
  jit_thread [0010c73c] at 0010ca3c
  cmd_format [00108860] at 00106f6c
  cmd_start [00108b90] at 001063ac
  search_dir [00108f64] at 00106e7c
  adj_cmd_get_file_list [0010911c] at 001091ac
  cmd_jiritsu_get_version [00109218] at 0010647c
  adj_cmd_set_file [001098b4] at 00106b0c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9b8
  adj_cmd_get_file [00109bd8] at 00106f2c
  cmd_high_capacity_get_file [0010bdf8] at 0010bef4
  adj_cmd_get_file2 [0010a050] at 001061dc
  cmd_high_capacity_get_file [0010bdf8] at 0010bf80
  adj_cmd_set_file2 [0010a744] at 0010659c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9e4
  adj_cmd_compare_media [0010aea4] at 00106c3c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9c4
  adj_cmd_set_firm [0010b49c] at 0010648c
  cmd_high_capacity_send_file [0010b8ac] at 0010b97c
  adj_cmd_get_file_hash [0010ba60] at 0010655c
  cmd_high_capacity_get_file [0010bdf8] at 0010bf64
  jit_thread [0010c73c] at 001061ec
  jiritsu_thread [001077ec] at 001077fc
LEVEL 3:
  ramdisk_mount [00109698] at 00106b6c
  adj_cmd_set_firm [0010b49c] at 0010b6b8
  jit_thread [0010c73c] at 0010caac
  cmd_mount [0010adb8] at 00106d9c
  cmd_mode [00108610] at 0010672c
  ramdisk_umount [00109710] at 001068cc
  adj_cmd_set_firm [0010b49c] at 0010b724
  adj_cmd_set_firm [0010b49c] at 0010b790
  adj_cmd_set_firm [0010b49c] at 0010b7e0
  release [0010c6a0] at 0010c714
  cmd_file_delete [00109838] at 001065fc
  adj_cmd_get_file_list [0010911c] at 0010702c
  cmd_high_capacity_get_file [0010bdf8] at 0010bf48
  cmd_high_capacity_send_file [0010b8ac] at 001068dc
  cmd_high_capacity_get_file [0010bdf8] at 001060dc
LEVEL 4:
  release [0010c6a0] at 0010663c
  ~CImJiritsu [0010c724] at 0010c730
  jit_thread [0010c73c] at 0010c990
  jit_thread [0010c73c] at 0010d158

CALLER CHAIN FOR ~CImJiritsu
----------------------------------------------
LEVEL 1:
  ~CImJiritsu [0010c724] at 00106a3c
  jiritsu_exit [00107648] at 00107688
LEVEL 2:

CALLER CHAIN FOR CFileAccess
----------------------------------------------
LEVEL 1:
  CFileAccess [001074a8] at 00106abc
  sys_file_create [00107d10] at 00107d44
  sys_file_create2 [00107df8] at 00107e74
  adj_cmd_get_file [00109bd8] at 00109c24
  adj_cmd_get_file2 [0010a050] at 0010a09c
  adj_cmd_get_file2 [0010a050] at 0010a22c
  adj_cmd_set_file2 [0010a744] at 0010a78c
  adj_cmd_compare_media [0010aea4] at 0010aee4
  adj_cmd_get_file_hash [0010ba60] at 0010baac
  mountInfoLoad [0010f9e0] at 0010fa18
  mountInfoSave [00110628] at 00110668
  copy [00110f58] at 00110fac
  copy [00110f58] at 00110fb4
LEVEL 2:
  adj_cmd_get_file [00109bd8] at 00106f2c
  cmd_high_capacity_get_file [0010bdf8] at 0010bef4
  adj_cmd_get_file2 [0010a050] at 001061dc
  cmd_high_capacity_get_file [0010bdf8] at 0010bf80
  adj_cmd_set_file2 [0010a744] at 0010659c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9e4
  adj_cmd_compare_media [0010aea4] at 00106c3c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9c4
  adj_cmd_get_file_hash [0010ba60] at 0010655c
  cmd_high_capacity_get_file [0010bdf8] at 0010bf64
  mountInfoLoad [0010f9e0] at 00106a6c
  fsync [0010f6d4] at 0010f724
  close [0010f840] at 0010f89c
  umount [0010fc40] at 0010fc8c
  open [0010fe6c] at 0010ff44
  read [00110110] at 001101c4
  write [0011039c] at 00110450
  seek [00110ba0] at 00110bfc
  stat [00110d50] at 00110dc0
  mkdir [00111618] at 001116bc
  getFileList [001120e8] at 00112180
  remove [00112330] at 00112448
  rename [001125e0] at 00112738
  rmdir [00112994] at 00112aa0
  mountInfoSave [00110628] at 00106c4c
  selection_mount [00110848] at 001109e8
  copy [00110f58] at 00106bec
  rename [001125e0] at 00112854
LEVEL 3:
  cmd_high_capacity_get_file [0010bdf8] at 001060dc
  cmd_high_capacity_send_file [0010b8ac] at 001068dc
  fsync [0010f6d4] at 001066dc
  sys_file_create2 [00107df8] at 00107f20
  adj_cmd_get_file [00109bd8] at 00109e20
  adj_cmd_get_file2 [0010a050] at 0010a280
  adj_cmd_get_file2 [0010a050] at 0010a3cc
  adj_cmd_set_file2 [0010a744] at 0010aadc
  adj_cmd_compare_media [0010aea4] at 0010afd8
  adj_cmd_compare_media [0010aea4] at 0010b0a8
  adj_cmd_get_file_hash [0010ba60] at 0010bcc4
  close [0010f840] at 0010f870
  close [0010f840] at 00106ebc
  sys_file_create [00107d10] at 00107d98
  sys_file_create [00107d10] at 00107da4
  sys_file_create2 [00107df8] at 00107f28
  sys_file_create2 [00107df8] at 00107f4c
  adj_cmd_get_file [00109bd8] at 00109e28
  adj_cmd_get_file [00109bd8] at 00109e84
  adj_cmd_get_file2 [0010a050] at 0010a1cc
  adj_cmd_get_file2 [0010a050] at 0010a288
  adj_cmd_get_file2 [0010a050] at 0010a2b8
  adj_cmd_get_file2 [0010a050] at 0010a3d4
  adj_cmd_set_file2 [0010a744] at 0010a7f8
  adj_cmd_set_file2 [0010a744] at 0010aae4
  adj_cmd_compare_media [0010aea4] at 0010af4c
  adj_cmd_compare_media [0010aea4] at 0010afe0
  adj_cmd_compare_media [0010aea4] at 0010b0b0
  adj_cmd_get_file_hash [0010ba60] at 0010bccc
  adj_cmd_get_file_hash [0010ba60] at 0010bd68
  mountInfoLoad [0010f9e0] at 0010fb68
  mountInfoLoad [0010f9e0] at 0010fb74
  mountInfoSave [00110628] at 00110770
  mountInfoSave [00110628] at 0011077c
  copy [00110f58] at 001111a4
  copy [00110f58] at 001111b8
  copy [00110f58] at 001111c0
  copy [00110f58] at 001111c8
  umount [0010fc40] at 00106cbc
  sys_umount [0010fc40] at 0010700c
  sys_media_mount [0010abe0] at 0010ad70
  cmd_mount [0010adb8] at 0010ae5c
  open [0010fe6c] at 001069dc
  sys_file_create [00107d10] at 00107d58
  sys_file_create2 [00107df8] at 00107f00
  adj_cmd_get_file [00109bd8] at 00109da8
  adj_cmd_get_file2 [0010a050] at 0010a244
  adj_cmd_get_file2 [0010a050] at 0010a350
  adj_cmd_set_file2 [0010a744] at 0010aa68
  adj_cmd_compare_media [0010aea4] at 0010af80
  adj_cmd_compare_media [0010aea4] at 0010b084
  adj_cmd_get_file_hash [0010ba60] at 0010bc50
  mountInfoLoad [0010f9e0] at 0010fa2c
  mountInfoSave [00110628] at 00110680
  copy [00110f58] at 00110ff4
  copy [00110f58] at 0011108c
  read [00110110] at 00106dfc
  adj_cmd_get_file [00109bd8] at 00109e04
  adj_cmd_get_file2 [0010a050] at 0010a3b0
  adj_cmd_compare_media [0010aea4] at 0010b09c
  adj_cmd_get_file_hash [0010ba60] at 0010bcac
  mountInfoLoad [0010f9e0] at 0010faa0
  copy [00110f58] at 00111120
  write [0011039c] at 00106efc
  sys_file_create2 [00107df8] at 00107f14
  adj_cmd_get_file2 [0010a050] at 0010a260
  adj_cmd_set_file2 [0010a744] at 0010aac4
  adj_cmd_compare_media [0010aea4] at 0010afcc
  mountInfoSave [00110628] at 0011071c
  copy [00110f58] at 00111188
  stat [00110d50] at 0010604c
  sys_file_chk_exist [00108224] at 00108264
  adj_cmd_get_file [00109bd8] at 00109cb0
  adj_cmd_get_file2 [0010a050] at 0010a2c4
  adj_cmd_compare_media [0010aea4] at 0010b02c
  adj_cmd_get_file_hash [0010ba60] at 0010bb5c
  copy [00110f58] at 00110fc4
  copy [00110f58] at 001110fc
  rename [001125e0] at 00112628
  mkdir [00111618] at 001065ac
  sys_dir_create [00107908] at 00107918
  sys_dir_create2 [00107964] at 0010799c
  getFileList [001120e8] at 0010609c
  search_dir [00108f64] at 00108fbc
  remove [00112330] at 001123cc
  rmdir [00112994] at 00112b54
  sys_file_remove2 [00112330] at 00106bcc
  remove [00112330] at 00106d2c
  sys_file_remove [00108350] at 0010836c
  cmd_file_delete2 [0010a4ac] at 0010a5c0
  rename [001125e0] at 00112774
  rename [001125e0] at 001128a8
  rmdir [00112994] at 0010641c
  sys_dir_remove [001082e0] at 001082fc
  cmd_file_delete2 [0010a4ac] at 0010a53c
  selection_mount [00110848] at 0010699c
  sys_selection_mount [00108028] at 0010803c
  mount [00110b88] at 00110b9c
LEVEL 4:
  sys_media_mount [0010abe0] at 0010637c
  cmd_mount [0010adb8] at 0010ae94
  adj_cmd_compare_media [0010aea4] at 0010aef8
  cmd_mount [0010adb8] at 00106d9c
  sys_file_chk_exist [00108224] at 0010617c
  sys_dir_remove [001082e0] at 001082f0
  sys_file_remove [00108350] at 00108360
  cmd_mode [00108610] at 00108690
  ramdisk_umount [00109710] at 00109724
  adj_cmd_set_file [001098b4] at 00109974
  adj_cmd_set_file2 [0010a744] at 0010a9a0
  cmd_mount [0010adb8] at 0010adfc
  adj_cmd_compare_media [0010aea4] at 0010af24
  adj_cmd_set_firm [0010b49c] at 0010b514
  adj_cmd_set_firm [0010b49c] at 0010b830
  jit_thread [0010c73c] at 0010c99c
  jit_thread [0010c73c] at 0010c9ac
  sys_dir_create [00107908] at 0010670c
  ramdisk_mount [00109698] at 001096c0
  cmd_mount [0010adb8] at 0010ae24
  sys_dir_create2 [00107964] at 00106aec
  sys_file_copy [001079c8] at 00107a1c
  adj_cmd_set_file2 [0010a744] at 0010a9f8
  search_dir [00108f64] at 00106e7c
  adj_cmd_get_file_list [0010911c] at 001091ac
  sys_file_remove [00108350] at 0010690c
  cmd_mode [00108610] at 00108758
  cmd_file_delete [00109838] at 00109884
  cmd_mount [0010adb8] at 0010ae68
  adj_cmd_compare_media [0010aea4] at 0010af30
  adj_cmd_set_firm [0010b49c] at 0010b808
  adj_cmd_set_firm [0010b49c] at 0010b864
  adj_cmd_set_firm [0010b49c] at 0010b874
  jit_thread [0010c73c] at 0010ca2c
  jit_thread [0010c73c] at 0010ca3c
  cmd_file_delete2 [0010a4ac] at 0010679c
  sys_dir_remove [001082e0] at 00106f5c
  ramdisk_umount [00109710] at 00109780
  sys_selection_mount [00108028] at 0010630c
  sys_media_mount [0010abe0] at 0010acec
  sys_media_mount [0010abe0] at 0010ad40
  sys_media_mount [0010abe0] at 0010ad54
  mount [00110b88] at 0010619c
  sys_mount [00108040] at 00108054

CALLER CHAIN FOR adj_cmd_compare_media
----------------------------------------------
LEVEL 1:
  adj_cmd_compare_media [0010aea4] at 00106c3c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9c4
LEVEL 2:
  cmd_high_capacity_send_file [0010b8ac] at 001068dc

CALLER CHAIN FOR packet_set_process_req_raw_data
----------------------------------------------
LEVEL 1:
  packet_set_process_req_raw_data [00108f14] at 00106cfc

CALLER CHAIN FOR CImJiritsu
----------------------------------------------
LEVEL 1:
  CImJiritsu [0010c388] at 00106fdc
  jiritsu_init [001074f0] at 00107608
LEVEL 2:

CALLER CHAIN FOR adj_cmd_get_file_list
----------------------------------------------
LEVEL 1:
  adj_cmd_get_file_list [0010911c] at 0010702c
  cmd_high_capacity_get_file [0010bdf8] at 0010bf48
LEVEL 2:
  cmd_high_capacity_get_file [0010bdf8] at 001060dc

CALLER CHAIN FOR jiritsu_logrec
----------------------------------------------
LEVEL 1:
  jiritsu_logrec [0010d6a4] at 0010703c
  jiritsu_cppdump_logrec [00107298] at 001072d0
  jiritsu_cpp_logrec [001072f8] at 00107338
  jiritsu_cpp_logrec [00107360] at 001073ac
  DebugCommand [00112c7c] at 00112cd0
  ExecuteSenserCommand [00112d74] at 00112e64
LEVEL 2:
  jiritsu_cppdump_logrec [00107298] at 00106a2c
  sys_dir_create [00107908] at 00107950
  sys_rm_tree [00107b10] at 00107c50
  sys_rm_tree [00107b10] at 00107c98
  sys_file_create [00107d10] at 00107d8c
  mode_file_write [001080b8] at 00108100
  mode_file_read [00108178] at 001081bc
  sys_file_chk_exist [00108224] at 001082a8
  sys_dir_remove [001082e0] at 00108334
  sys_file_remove [00108350] at 001083a4
  cmd_format [00108860] at 00108b18
  cmd_start [00108b90] at 00108e28
  search_dir [00108f64] at 00109088
  cmd_jiritsu_get_version [00109218] at 001092ac
  cmd_jiritsu_get_version [00109218] at 00109300
  adj_cmd_set_file [001098b4] at 00109a54
  adj_cmd_set_file [001098b4] at 00109ae4
  adj_cmd_set_file [001098b4] at 00109b08
  adj_cmd_get_file [00109bd8] at 00109d54
  adj_cmd_get_file [00109bd8] at 00109ddc
  adj_cmd_get_file2 [0010a050] at 0010a2e8
  adj_cmd_get_file2 [0010a050] at 0010a388
  adj_cmd_set_file2 [0010a744] at 0010aaa4
  adj_cmd_set_file2 [0010a744] at 0010ab30
  adj_cmd_set_file2 [0010a744] at 0010ab54
  adj_cmd_compare_media [0010aea4] at 0010afb0
  adj_cmd_compare_media [0010aea4] at 0010b048
  adj_cmd_set_firm [0010b49c] at 0010b718
  adj_cmd_get_file_hash [0010ba60] at 0010bbf8
  adj_cmd_get_file_hash [0010ba60] at 0010bc88
  jit_thread [0010c73c] at 0010c958
  jit_thread [0010c73c] at 0010c97c
  jit_thread [0010c73c] at 0010cb80
  jit_thread [0010c73c] at 0010cbe4
  jit_thread [0010c73c] at 0010cc8c
  jit_thread [0010c73c] at 0010cd78
  jit_thread [0010c73c] at 0010cdd0
  jit_thread [0010c73c] at 0010ceec
  jit_thread [0010c73c] at 0010d078
  jit_thread [0010c73c] at 0010d12c
  jiritsu_cpp_logrec [001072f8] at 0010675c
  jiritsu_init [001074f0] at 00107520
  jiritsu_init [001074f0] at 00107530
  jiritsu_init [001074f0] at 001075ac
  jiritsu_sus [001076a4] at 001076b8
  jiritsu_sus [001076a4] at 001076c8
  jiritsu_sus [001076a4] at 001076ec
  jiritsu_res [001076f8] at 00107724
  jiritsu_res [001076f8] at 00107734
  jiritsu_res [001076f8] at 0010777c
  sys_dir_create [00107908] at 00107930
  sys_rm_tree [00107b10] at 00107b5c
  sys_rm_tree [00107b10] at 00107c30
  sys_rm_tree [00107b10] at 00107c78
  sys_rm_tree [00107b10] at 00107cbc
  sys_file_create [00107d10] at 00107d6c
  mode_file_write [001080b8] at 00108168
  mode_file_read [00108178] at 00108214
  sys_dir_remove [001082e0] at 00108314
  sys_file_remove [00108350] at 00108384
  cmd_format [00108860] at 001088cc
  cmd_format [00108860] at 0010898c
  cmd_format [00108860] at 00108a70
  cmd_format [00108860] at 00108a9c
  cmd_format [00108860] at 00108af8
  cmd_start [00108b90] at 00108c04
  cmd_start [00108b90] at 00108c50
  cmd_start [00108b90] at 00108ca0
  cmd_start [00108b90] at 00108d08
  cmd_start [00108b90] at 00108d20
  cmd_start [00108b90] at 00108d48
  cmd_start [00108b90] at 00108d60
  cmd_start [00108b90] at 00108d78
  cmd_start [00108b90] at 00108d90
  cmd_start [00108b90] at 00108da8
  cmd_start [00108b90] at 00108dc0
  cmd_start [00108b90] at 00108dd8
  cmd_start [00108b90] at 00108df0
  cmd_start [00108b90] at 00108e08
  cmd_jiritsu_get_version [00109218] at 00109384
  cmd_factory [00109400] at 00109434
  cmd_factory [00109400] at 001094e4
  cmd_factory [00109400] at 00109520
  adj_cmd_get_file [00109bd8] at 00109d18
  adj_cmd_get_file [00109bd8] at 00109dbc
  adj_cmd_set_file2 [0010a744] at 0010aa0c
  adj_cmd_set_firm [0010b49c] at 0010b4fc
  adj_cmd_set_firm [0010b49c] at 0010b52c
  adj_cmd_set_firm [0010b49c] at 0010b560
  adj_cmd_set_firm [0010b49c] at 0010b5a0
  adj_cmd_set_firm [0010b49c] at 0010b640
  adj_cmd_set_firm [0010b49c] at 0010b7cc
  adj_cmd_set_firm [0010b49c] at 0010b7f8
  adj_cmd_set_firm [0010b49c] at 0010b820
  adj_cmd_set_firm [0010b49c] at 0010b84c
  adj_cmd_get_file_hash [0010ba60] at 0010bbbc
  cmd_high_capacity_get_file [0010bdf8] at 0010bf94
  init [0010c4c4] at 0010c5dc
  init [0010c4c4] at 0010c5f0
  exit [0010c604] at 0010c620
  exit [0010c604] at 0010c630
  exit [0010c604] at 0010c660
  exit [0010c604] at 0010c67c
  release [0010c6a0] at 0010c6dc
  jit_thread [0010c73c] at 0010c7b8
  jit_thread [0010c73c] at 0010c844
  jit_thread [0010c73c] at 0010c89c
  jit_thread [0010c73c] at 0010c9d0
  jit_thread [0010c73c] at 0010ca04
  jit_thread [0010c73c] at 0010ca54
  jit_thread [0010c73c] at 0010cac0
  jit_thread [0010c73c] at 0010cb0c
  jit_thread [0010c73c] at 0010cc28
  jit_thread [0010c73c] at 0010cce4
  jit_thread [0010c73c] at 0010ce8c
  jit_thread [0010c73c] at 0010cfc4
  jit_thread [0010c73c] at 0010d0c4
  jit_thread [0010c73c] at 0010d150
  run [0010d1c8] at 0010d1fc
  run [0010d1c8] at 0010d250
  stop [0010d2e8] at 0010d330
  stop [0010d2e8] at 0010d390
  sync_free_dmm_buffer [0010d73c] at 0010d7fc
  PhysToLogi [0010d940] at 0010da00
  sync_alloc_dmm_buffer [0010da38] at 0010dc2c
  jiritsu_cpp_logrec [00107360] at 0010615c
  jiritsu_init [001074f0] at 001075e8
  jiritsu_res [001076f8] at 001077b8
  sys_file_chk_exist [00108224] at 00108288
  sys_tar_process [001083c0] at 0010847c
  sys_set_timeofday [001084ec] at 001085a4
  cmd_format [00108860] at 00108930
  cmd_format [00108860] at 00108b5c
  cmd_jiritsu_get_version [00109218] at 001092e8
  cmd_jiritsu_get_version [00109218] at 0010933c
  cmd_jiritsu_get_version [00109218] at 001093a8
  adj_cmd_set_file_path [00109570] at 001095ac
  ramdisk_mount [00109698] at 001096f8
  ramdisk_umount [00109710] at 0010975c
  adj_cmd_set_file [001098b4] at 001099b4
  adj_cmd_set_file [001098b4] at 00109a34
  adj_cmd_set_file [001098b4] at 00109aa4
  adj_cmd_get_file [00109bd8] at 00109e44
  adj_cmd_get_file2 [0010a050] at 0010a368
  adj_cmd_get_file2 [0010a050] at 0010a3f0
  adj_cmd_set_file2 [0010a744] at 0010a9ec
  adj_cmd_set_file2 [0010a744] at 0010aa84
  adj_cmd_set_file2 [0010a744] at 0010ab00
  adj_cmd_compare_media [0010aea4] at 0010af98
  adj_cmd_compare_media [0010aea4] at 0010affc
  adj_cmd_compare_media [0010aea4] at 0010b06c
  adj_cmd_compare_media [0010aea4] at 0010b0f0
  adj_cmd_set_firm [0010b49c] at 0010b6fc
  adj_cmd_set_firm [0010b49c] at 0010b76c
  adj_cmd_set_firm [0010b49c] at 0010b780
  adj_cmd_get_file_hash [0010ba60] at 0010bc68
  adj_cmd_get_file_hash [0010ba60] at 0010bce8
  init [0010c4c4] at 0010c50c
  jit_thread [0010c73c] at 0010c7cc
  jit_thread [0010c73c] at 0010c7f8
  jit_thread [0010c73c] at 0010c820
  sync_free_dmm_buffer [0010d73c] at 0010d870
  sync_free_dmm_buffer [0010d73c] at 0010d8c0
  sync_alloc_dmm_buffer [0010da38] at 0010dab4
  sync_alloc_dmm_buffer [0010da38] at 0010dbb0
  sync_alloc_dmm_buffer [0010da38] at 0010dbf0
  DebugCommand [00112c7c] at 00106a4c
  ExecuteSenserCommand [00112d74] at 00112ee0
  ExecuteSenserCommand [00112d74] at 001067ec
  cmd_high_capacity_get_file [0010bdf8] at 0010bfac
LEVEL 3:
  sys_dir_create [00107908] at 0010670c
  ramdisk_mount [00109698] at 001096c0
  cmd_mount [0010adb8] at 0010ae24
  sys_rm_tree [00107b10] at 0010671c
  sys_rm_tree [00107b10] at 00107c04
  cmd_format [00108860] at 0010890c
  mode_file_write [001080b8] at 001061bc
  cmd_mode [00108610] at 001087cc
  mode_file_read [00108178] at 0010610c
  cmd_mode [00108610] at 001086a4
  cmd_start [00108b90] at 00108bd8
  sys_file_chk_exist [00108224] at 0010617c
  sys_dir_remove [001082e0] at 001082f0
  sys_file_remove [00108350] at 00108360
  cmd_mode [00108610] at 00108690
  ramdisk_umount [00109710] at 00109724
  adj_cmd_set_file [001098b4] at 00109974
  adj_cmd_set_file2 [0010a744] at 0010a9a0
  cmd_mount [0010adb8] at 0010adfc
  adj_cmd_compare_media [0010aea4] at 0010af24
  adj_cmd_set_firm [0010b49c] at 0010b514
  adj_cmd_set_firm [0010b49c] at 0010b830
  jit_thread [0010c73c] at 0010c99c
  jit_thread [0010c73c] at 0010c9ac
  sys_dir_remove [001082e0] at 00106f5c
  ramdisk_umount [00109710] at 00109780
  sys_file_remove [00108350] at 0010690c
  cmd_mode [00108610] at 00108758
  cmd_file_delete [00109838] at 00109884
  cmd_mount [0010adb8] at 0010ae68
  adj_cmd_compare_media [0010aea4] at 0010af30
  adj_cmd_set_firm [0010b49c] at 0010b808
  adj_cmd_set_firm [0010b49c] at 0010b864
  adj_cmd_set_firm [0010b49c] at 0010b874
  jit_thread [0010c73c] at 0010ca2c
  jit_thread [0010c73c] at 0010ca3c
  cmd_format [00108860] at 00106f6c
  cmd_start [00108b90] at 001063ac
  search_dir [00108f64] at 00106e7c
  adj_cmd_get_file_list [0010911c] at 001091ac
  cmd_jiritsu_get_version [00109218] at 0010647c
  adj_cmd_set_file [001098b4] at 00106b0c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9b8
  adj_cmd_get_file [00109bd8] at 00106f2c
  cmd_high_capacity_get_file [0010bdf8] at 0010bef4
  adj_cmd_get_file2 [0010a050] at 001061dc
  cmd_high_capacity_get_file [0010bdf8] at 0010bf80
  adj_cmd_set_file2 [0010a744] at 0010659c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9e4
  adj_cmd_compare_media [0010aea4] at 00106c3c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9c4
  adj_cmd_set_firm [0010b49c] at 0010648c
  cmd_high_capacity_send_file [0010b8ac] at 0010b97c
  adj_cmd_get_file_hash [0010ba60] at 0010655c
  cmd_high_capacity_get_file [0010bdf8] at 0010bf64
  jit_thread [0010c73c] at 001061ec
  jiritsu_thread [001077ec] at 001077fc
  cmd_factory [00109400] at 00106dac
  cmd_high_capacity_get_file [0010bdf8] at 001060dc
  init [0010c4c4] at 00106d3c
  jiritsu_init [001074f0] at 00107614
  cmd_start [00108b90] at 00108c6c
  exit [0010c604] at 001060fc
  jiritsu_exit [00107648] at 00107678
  release [0010c6a0] at 0010663c
  ~CImJiritsu [0010c724] at 0010c730
  jit_thread [0010c73c] at 0010c990
  jit_thread [0010c73c] at 0010d158
  run [0010d1c8] at 0010666c
  cmd_start [00108b90] at 00108e3c
  stop [0010d2e8] at 0010656c
  cmd_format [00108860] at 00108970
  sync_free_dmm_buffer [0010d73c] at 00106b1c
  dmm_free [0010d8fc] at 0010d90c
  sync_alloc_dmm_buffer [0010da38] at 0010dae8
  PhysToLogi [0010d940] at 00106a1c
  sync_alloc_dmm_buffer [0010da38] at 0010dcac
  sync_alloc_dmm_buffer [0010da38] at 00106f8c
  dmm_alloc [0010dd1c] at 0010dd54
  sys_tar_process [001083c0] at 001069fc
  sys_tar_extract [001084d0] at 001084d8
  sys_tar_compress [001084dc] at 001084e8
  sys_set_timeofday [001084ec] at 0010682c
  cmd_debug [00108e60] at 00108e88
  adj_cmd_set_file_path [00109570] at 0010660c
  cmd_high_capacity_send_file [0010b8ac] at 0010b9d4
  ramdisk_mount [00109698] at 00106b6c
  adj_cmd_set_firm [0010b49c] at 0010b6b8
  jit_thread [0010c73c] at 0010caac
  ramdisk_umount [00109710] at 001068cc
  adj_cmd_set_firm [0010b49c] at 0010b724
  adj_cmd_set_firm [0010b49c] at 0010b790
  adj_cmd_set_firm [0010b49c] at 0010b7e0
  release [0010c6a0] at 0010c714
LEVEL 4:
  cmd_mount [0010adb8] at 00106d9c
  cmd_mode [00108610] at 0010672c
  cmd_file_delete [00109838] at 001065fc
  adj_cmd_get_file_list [0010911c] at 0010702c
  cmd_high_capacity_get_file [0010bdf8] at 0010bf48
  cmd_high_capacity_send_file [0010b8ac] at 001068dc
  ~CImJiritsu [0010c724] at 00106a3c
  jiritsu_exit [00107648] at 00107688
  dmm_free [0010d8fc] at 00106b3c
  cmd_high_capacity_send_file [0010b8ac] at 0010b988
  cmd_high_capacity_get_file [0010bdf8] at 0010bf08
  cmd_high_capacity_get_file [0010bdf8] at 0010bfbc
  ~DmmMgr [0010d920] at 0010d930
  dmm_alloc [0010dd1c] at 001067cc
  adj_cmd_get_file_list [0010911c] at 00109178
  adj_cmd_set_file_path [00109570] at 001095d4
  adj_cmd_set_file [001098b4] at 001099e0
  adj_cmd_get_file [00109bd8] at 00109d8c
  adj_cmd_get_file2 [0010a050] at 0010a184
  adj_cmd_get_file2 [0010a050] at 0010a324
  adj_cmd_set_file2 [0010a744] at 0010a888
  adj_cmd_set_file2 [0010a744] at 0010aa30
  adj_cmd_set_firm [0010b49c] at 0010b628
  adj_cmd_get_file_hash [0010ba60] at 0010bc24
  DmmMgr [0010dd88] at 0010dda0
  sys_tar_extract [001084d0] at 0010687c
  adj_cmd_set_firm [0010b49c] at 0010b7b4
  jit_thread [0010c73c] at 0010c9f0
  sys_tar_compress [001084dc] at 0010601c
  adj_cmd_set_firm [0010b49c] at 0010b588
  cmd_debug [00108e60] at 0010636c

CALLER CHAIN FOR jiritsu_init
----------------------------------------------
LEVEL 1:

CALLER CHAIN FOR jiritsu_exit
----------------------------------------------
LEVEL 1:

CALLER CHAIN FOR jiritsu_sus
----------------------------------------------
LEVEL 1:

CALLER CHAIN FOR jiritsu_res
----------------------------------------------
LEVEL 1:

CALLER CHAIN FOR jiritsu_inact
----------------------------------------------
LEVEL 1:

CALLER CHAIN FOR jiritsu_act
----------------------------------------------
LEVEL 1:

CALLER CHAIN FOR jiritsu_thread
----------------------------------------------
LEVEL 1:

CALLER CHAIN FOR ~FileAccessException
----------------------------------------------
LEVEL 1:

==================================================
REFERENCES TO IMPORTANT GLOBALS / STRINGS

ADDRESS: 0014b848
DATA: ??
  XREF 0010a1b8 TYPE=READ FUNCTION=adj_cmd_get_file2
  XREF 0010a1c4 TYPE=WRITE FUNCTION=adj_cmd_get_file2
  XREF 0010a554 TYPE=READ FUNCTION=cmd_file_delete2
  XREF 0010a560 TYPE=WRITE FUNCTION=cmd_file_delete2
  XREF 001095f0 TYPE=READ FUNCTION=adj_cmd_set_file_path
  XREF 00109614 TYPE=WRITE FUNCTION=adj_cmd_set_file_path
  XREF 00109664 TYPE=WRITE FUNCTION=adj_cmd_set_file_path
  XREF 00109fe0 TYPE=READ FUNCTION=get_access_filename
  XREF 0010a7e0 TYPE=READ FUNCTION=adj_cmd_set_file2
  XREF 0010a7ec TYPE=WRITE FUNCTION=adj_cmd_set_file2

ADDRESS: 0014bc50
DATA: ??
  XREF 0010b980 TYPE=READ FUNCTION=cmd_high_capacity_send_file
  XREF 0010b98c TYPE=READ FUNCTION=cmd_high_capacity_send_file
  XREF 0010b9a8 TYPE=WRITE FUNCTION=cmd_high_capacity_send_file
  XREF 0010b9dc TYPE=READ FUNCTION=cmd_high_capacity_send_file
  XREF 0010b9cc TYPE=READ FUNCTION=cmd_high_capacity_send_file
  XREF 0010b9b0 TYPE=READ FUNCTION=cmd_high_capacity_send_file
  XREF 0010b974 TYPE=READ FUNCTION=cmd_high_capacity_send_file
  XREF 0010b8e8 TYPE=READ FUNCTION=cmd_high_capacity_send_file
  XREF 0010b924 TYPE=WRITE FUNCTION=cmd_high_capacity_send_file
  XREF 0010be2c TYPE=READ FUNCTION=cmd_high_capacity_get_file
  XREF 0010be8c TYPE=WRITE FUNCTION=cmd_high_capacity_get_file
  XREF 0010be90 TYPE=READ FUNCTION=cmd_high_capacity_get_file
  XREF 0010bfb8 TYPE=READ FUNCTION=cmd_high_capacity_get_file
  XREF 0010bfc0 TYPE=READ FUNCTION=cmd_high_capacity_get_file
  XREF 0010bfe0 TYPE=WRITE FUNCTION=cmd_high_capacity_get_file
  XREF 0010bfa0 TYPE=READ FUNCTION=cmd_high_capacity_get_file
  XREF 0010bf04 TYPE=READ FUNCTION=cmd_high_capacity_get_file
  XREF 0010bf0c TYPE=READ FUNCTION=cmd_high_capacity_get_file
  XREF 0010bf2c TYPE=WRITE FUNCTION=cmd_high_capacity_get_file
  XREF 0010bf74 TYPE=READ FUNCTION=cmd_high_capacity_get_file
  XREF 0010bf58 TYPE=READ FUNCTION=cmd_high_capacity_get_file
  XREF 0010bf3c TYPE=READ FUNCTION=cmd_high_capacity_get_file
  XREF 0010bee8 TYPE=READ FUNCTION=cmd_high_capacity_get_file
  XREF 00108eec TYPE=READ FUNCTION=packet_set_process_res_raw_data
  XREF 00108f2c TYPE=READ FUNCTION=packet_set_process_req_raw_data

ADDRESS: 0014bc58
DATA: ??
  XREF 00107808 TYPE=READ FUNCTION=getImInst
  XREF 0010a20c TYPE=READ FUNCTION=adj_cmd_get_file2
  XREF 0010a24c TYPE=READ FUNCTION=adj_cmd_get_file2
  XREF 0010a264 TYPE=READ FUNCTION=adj_cmd_get_file2
  XREF 0010a290 TYPE=READ FUNCTION=adj_cmd_get_file2
  XREF 0010a148 TYPE=READ FUNCTION=adj_cmd_get_file2
  XREF 00108900 TYPE=READ FUNCTION=cmd_format
  XREF 001075f4 TYPE=READ FUNCTION=jiritsu_init
  XREF 00107610 TYPE=WRITE FUNCTION=jiritsu_init
  XREF 00107670 TYPE=READ FUNCTION=jiritsu_exit
  XREF 0010767c TYPE=READ FUNCTION=jiritsu_exit
  XREF 00107694 TYPE=WRITE FUNCTION=jiritsu_exit
  XREF 001076d0 TYPE=READ FUNCTION=jiritsu_sus
  XREF 001077c0 TYPE=READ FUNCTION=jiritsu_res
  XREF 0010a8a8 TYPE=READ FUNCTION=adj_cmd_set_file2
  XREF 0010a8e0 TYPE=READ FUNCTION=adj_cmd_set_file2
  XREF 0010a8f0 TYPE=READ FUNCTION=adj_cmd_set_file2
  XREF 0010a908 TYPE=READ FUNCTION=adj_cmd_set_file2
  XREF 0010a918 TYPE=READ FUNCTION=adj_cmd_set_file2
  XREF 00108c3c TYPE=READ FUNCTION=cmd_start
  XREF 00108c74 TYPE=READ FUNCTION=cmd_start
  XREF 00108e34 TYPE=READ FUNCTION=cmd_start
  XREF 00108cc4 TYPE=READ FUNCTION=cmd_start
  XREF 001077f4 TYPE=READ FUNCTION=jiritsu_thread

ADDRESS: 00113754
DATA: 2Fh    /
  XREF 001108b0 TYPE=PARAM FUNCTION=selection_mount
  XREF 0010f87c TYPE=PARAM FUNCTION=close
  XREF 0010fc70 TYPE=PARAM FUNCTION=umount
  XREF 0010a138 TYPE=PARAM FUNCTION=adj_cmd_get_file2
  XREF 0010a5b4 TYPE=PARAM FUNCTION=cmd_file_delete2
  XREF 0011215c TYPE=PARAM FUNCTION=getFileList
  XREF 001091a8 TYPE=PARAM FUNCTION=adj_cmd_get_file_list
  XREF 001101a0 TYPE=PARAM FUNCTION=read
  XREF 0010f574 TYPE=PARAM FUNCTION=convertPath
  XREF 00110d90 TYPE=PARAM FUNCTION=stat
  XREF 001129cc TYPE=PARAM FUNCTION=rmdir
  XREF 00111ca4 TYPE=PARAM FUNCTION=getFileList_Fsys
  XREF 00112654 TYPE=PARAM FUNCTION=rename
  XREF 00112664 TYPE=PARAM FUNCTION=rename
  XREF 00111698 TYPE=PARAM FUNCTION=mkdir
  XREF 0010ff20 TYPE=PARAM FUNCTION=open
  XREF 0010bb80 TYPE=PARAM FUNCTION=adj_cmd_get_file_hash
  XREF 0010f708 TYPE=PARAM FUNCTION=fsync
  XREF 00112428 TYPE=PARAM FUNCTION=remove
  XREF 0010a850 TYPE=PARAM FUNCTION=adj_cmd_set_file2
  XREF 00109004 TYPE=PARAM FUNCTION=search_dir
  XREF 0011042c TYPE=PARAM FUNCTION=write
  XREF 00110be0 TYPE=PARAM FUNCTION=seek
  XREF 00109cd4 TYPE=PARAM FUNCTION=adj_cmd_get_file
  XREF 0010ace4 TYPE=PARAM FUNCTION=sys_media_mount
  XREF 0010ad34 TYPE=PARAM FUNCTION=sys_media_mount
  XREF 0010ad48 TYPE=PARAM FUNCTION=sys_media_mount
  XREF 0010ad6c TYPE=PARAM FUNCTION=sys_media_mount

ADDRESS: 00136813
DATA: "/tmp/jiritsu/ramdsk_libJit"
  XREF 0010c710 TYPE=PARAM FUNCTION=release
  XREF 0010caa8 TYPE=PARAM FUNCTION=jit_thread

ADDRESS: 00136900
DATA: "/tmp/jiritsu/jinit"
  XREF 0010c92c TYPE=PARAM FUNCTION=jit_thread

ADDRESS: 00136a00
DATA: "/tmp/jiritsu/ramdsk_libJit/libJit.so"
  XREF 0010caf4 TYPE=PARAM FUNCTION=jit_thread
  XREF 0010cb4c TYPE=PARAM FUNCTION=jit_thread
  XREF 0010ce68 TYPE=PARAM FUNCTION=jit_thread
  XREF 0010cf94 TYPE=PARAM FUNCTION=jit_thread

ADDRESS: 001139d2
DATA: "/tmp/jiritsu/libJit.so"
  XREF 00109960 TYPE=PARAM FUNCTION=adj_cmd_set_file
  XREF 00109ac0 TYPE=PARAM FUNCTION=adj_cmd_set_file
  XREF 00109acc TYPE=PARAM FUNCTION=adj_cmd_set_file
  XREF 0010c5b8 TYPE=PARAM FUNCTION=init
  XREF 00109ae8 TYPE=PARAM FUNCTION=adj_cmd_set_file
  XREF 00109afc TYPE=PARAM FUNCTION=adj_cmd_set_file
  XREF 0010d22c TYPE=PARAM FUNCTION=run
  XREF 0010d2c4 TYPE=PARAM FUNCTION=run
  XREF 0010d308 TYPE=PARAM FUNCTION=stop
  XREF 00109fbc TYPE=PARAM FUNCTION=get_access_filename
  XREF 0010a98c TYPE=PARAM FUNCTION=adj_cmd_set_file2
  XREF 0010ab10 TYPE=PARAM FUNCTION=adj_cmd_set_file2
  XREF 0010ab20 TYPE=PARAM FUNCTION=adj_cmd_set_file2
  XREF 0010ab34 TYPE=PARAM FUNCTION=adj_cmd_set_file2
  XREF 0010ab44 TYPE=PARAM FUNCTION=adj_cmd_set_file2
  XREF 0010980c TYPE=DATA FUNCTION=get_jiritsu_area_filename

ADDRESS: 001140f7
DATA: "JIRITSU_START"
  XREF 0010c0fc TYPE=PARAM FUNCTION=[outside function]

==================================================
RELEVANT STRINGS
0010253a : _Z22jiritsu_cppdump_logrechPKcPhj
0010255c : jiritsu_logrec
0010256b : _Z18jiritsu_cpp_logrechPKc
00102586 : _Z18jiritsu_cpp_logrechPKcj
001025d9 : _ZN10libJiritsu11CFileAccessC2Ev
00102601 : _ZN10libJiritsu11CFileAccessC1Ev
00102622 : jiritsu_init
0010265b : _ZN10IM_JIRITSU10CImJiritsuC1Ev
0010267b : _ZN10IM_JIRITSU10CImJiritsu4initEv
001026c9 : jiritsu_exit
001026ee : _ZN10IM_JIRITSU10CImJiritsu4exitEv
00102711 : _ZN10IM_JIRITSU10CImJiritsuD1Ev
00102731 : jiritsu_sus
0010273d : _ZN10IM_JIRITSU10CImJiritsu3susEv
0010275f : jiritsu_res
0010276b : _ZN10IM_JIRITSU10CImJiritsu3resEv
0010278d : jiritsu_inact
0010279b : jiritsu_act
001027a7 : jiritsu_thread
001027b6 : _ZN10IM_JIRITSU10CImJiritsu10jit_threadEPv
0010283a : _ZN10libJiritsu11CFileAccess5mkdirEPKc
001028ae : _ZN10libJiritsu11CFileAccess6removeEPKc
00102926 : _ZN10libJiritsu11CFileAccess4openEPKci
0010294d : _ZN10libJiritsu11CFileAccess5closeEv
0010299a : _ZN10libJiritsu11CFileAccess5writeEPKvm
001029c2 : _ZN10libJiritsu11CFileAccess5fsyncEv
00102a0c : _ZN10libJiritsu11CFileAccess15selection_mountEPKcS2_S2_S2_mPKv
00102a55 : _ZN10libJiritsu11CFileAccess5mountEPKcS2_S2_mPKv
00102a91 : _ZN10libJiritsu11CFileAccess6umountEPKc
00102b06 : _ZN10libJiritsu11CFileAccess4statEPKcP13tag_FILE_INFO
00102b4b : _ZN10libJiritsu11CFileAccess5rmdirEPKc
00102c04 : _ZN10IM_JIRITSU10CImJiritsu4stopEv
00102c42 : _ZN10IM_JIRITSU10CImJiritsu3runEPKc
00102d0a : _ZN10libJiritsu11CFileAccess11getFileListEPKcS2_PSt6vectorI13tag_FILE_INFOSaIS4_EEb
00102d9a : cmd_jiritsu_get_version
00102e1e : get_jiritsu_area_filename
00102ea9 : _ZN10libJiritsu11CFileAccess4readEPvm
00103065 : _ZN7Jiritsu14CParserControl20ExecuteSenserCommandEP10OsalPacketP6DmmMgrPj
001030af : _ZN10IM_JIRITSU10CImJiritsuC2Ev
001030cf : _ZN10IM_JIRITSU10CImJiritsu5inactEv
001030f3 : _ZN10IM_JIRITSU10CImJiritsu3actEv
00103115 : _ZN10IM_JIRITSU10CImJiritsu3reqEjNS0_11IMJ_REQUESTEPKcS3_S3_j
001031b3 : _ZN10IM_JIRITSU10CImJiritsu7releaseEv
001031e7 : _ZN10IM_JIRITSU10CImJiritsuD2Ev
0010327a : _ZN11JiritsuBlog5writeEP12LOGREC_PARAM
001032a1 : _ZN11JiritsuBlog8instanceEv
001035ec : _ZN10libJiritsu19FileAccessExceptionD2Ev
00103615 : _ZTVN10libJiritsu19FileAccessExceptionE
00103656 : _ZN10libJiritsu19FileAccessExceptionD1Ev
0010367f : _ZN10libJiritsu19FileAccessExceptionD0Ev
001036a8 : _ZN10libJiritsu11CFileAccess11convertPathEPKcS2_Pci
001036dc : _ZN10libJiritsu11CFileAccess15mountInfoDeleteEv
00103740 : _ZTIN10libJiritsu19FileAccessExceptionE
001037ab : _ZN10libJiritsu11CFileAccess13mountInfoLoadEP15tag_DEVICE_INFO
0010382c : _ZN10libJiritsu11CFileAccess13mountInfoSaveEPKcS2_S2_
0010389d : _ZN10libJiritsu11CFileAccess4seekEii
001038dc : _ZN10libJiritsu11CFileAccess4copyEPKcS2_b
00103906 : _ZN10libJiritsu11CFileAccess10mkdir_FsysEPKcS2_
00103941 : _ZN10libJiritsu11CFileAccess11mkdir_POSIXEPKc
00103aa0 : _ZN10libJiritsu11CFileAccess16getFileList_FsysEPKcS2_S2_PSt6vectorI13tag_FILE_INFOSaIS4_EEb
00103b24 : _ZN10libJiritsu11CFileAccess17getFileList_POSIXEPKcS2_PSt6vectorI13tag_FILE_INFOSaIS4_EEb
00103b92 : _ZN10libJiritsu11CFileAccess6renameEPKcS2_b
00103be3 : _ZTSN10libJiritsu19FileAccessExceptionE
00103c78 : _ZN7Jiritsu14CParserControl12DebugCommandEP22tag_ParserSensReqParamP22tag_ParserSensResParam
00103e0e : libJiritsu.so
00113183 : jiritsu_init:
00113197 : /tmp/jmode
001131d5 : jiritsu_sus:
001131e2 : jiritsu_res
0011348a : jiritsu
001134f4 : /tmp/jbusy
00113780 : /tmp/jiritsu/ver.txt
00113795 : cmd_jiritsu_get_version: file non-existent
001137c0 : cmd_jiritsu_get_version: open err fd_mem = %d
001137ee : cmd_jiritsu_get_version: file
0011380c : cmd_jiritsu_get_version: read err fd_file = %d
0011383e : cmd_jiritsu_get_version: split err
00113861 : cmd_jiritsu_get_version: Response DataSize over err SIZE = %d
001139a6 : /tmp/jiritsu/tmmc.jit
001139bc : /tmp/jiritsu/DIAC.csv
001139d2 : /tmp/jiritsu/libJit.so
001139e9 : /tmp/jiritsu/jit.log
001139fe : /tmp/jiritsu/history.txt
00113a1d : /tmp/jiritsu/*
00113dad : jiritsu running
00113dbd : Jiritsu partition mount error.
00113ddc : /tmp/jiritsu.bak.tar
00113e30 : /tmp/jiritsu.bak.hash
00113e7e : /tmp/jiritsu/jiritsu.hash
00113eb8 : /tmp/jiritsu/ramdsk
00113ecc : /tmp/jiritsu/ramdsk/jiritsu.dat
00113f6f : /tmp/jiritsu/jcount
00113f83 : Jiritsu count file delete error.
001140cd : JIRITSU_MODE
001140da : JIRITSU_MOUNT
001140e8 : JIRITSU_FORMAT
001140f7 : JIRITSU_START
00114105 : JIRITSU_DEBUG
00114113 : JIRITSU_FIRMUP
00114122 : JIRITSU_SET_FILE
00114133 : JIRITSU_GET_FILE
00114183 : JIRITSU_COMPARE_MEDIA
001141ad : JIRITSU_FACTORY
001141bd : JIRITSU_SET_FILE_PATH
001141d3 : JIRITSU_SET_FILE2
001141e5 : JIRITSU_GET_FILE2
00114220 : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_AWB32_CHK.bin
00114262 : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_AWB58_CHK.bin
001142a4 : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_AWB_ADJ_ND.bin
001142e7 : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_AWB_CALC_CORR.bin
0011432d : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_DEVICE_SET_MANUAL_OFF.bin
0011437b : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_DEVICE_SET_MANUAL_ON_LM_AWB.bin
001143cf : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_DEVICE_SET_MANUAL_ON_LM_AWB_KIJUN.bin
00114429 : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_DEVICE_SET_MANUAL_ON_ND.bin
00114479 : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_DEVICE_SET_MANUAL_ON_STRB.bin
001144cb : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_GAWAKU_CHK_9CHART.bin
00114515 : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_HUEGAIN32_CALC_CORR.bin
00114561 : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_LMAT_ADJ.bin
001145a2 : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_LMAT_CALC_COLOR_CORR.bin
001145ef : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_LMAT_GET_COLOR_DATA.bin
0011463b : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_LMAT_GET_SHD_DATA.bin
00114685 : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_STRB.bin
001146c2 : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_LMAT_CALC_MINIRAW_COLOR_CORR.bin
00114717 : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_AWB32_CALC_CORR.bin
0011475f : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_AWB58_CALC_CORR.bin
001147a7 : /tmp/jiritsu/Cam_AdjustGuide_Files/Req_Files/REQ_CC_DEVICE_SET_MANUAL_ON_EQUIP.bin
001147fa : /tmp/jiritsu/Cam_AdjustGuide_Files/Res_Files/RES_CC_AWB_GET_CORR.bin
0011483f : /tmp/jiritsu/Cam_AdjustGuide_Files/Res_Files/RES_CC_AWB_GET_PARAM.bin
00114885 : /tmp/jiritsu/Cam_AdjustGuide_Files/Res_Files/RES_CC_AWB_GET_PARAM_ND.bin
001148ce : /tmp/jiritsu/Cam_AdjustGuide_Files/Res_Files/RES_CC_AWB32_CHK_GET_PARAM.bin
0011491a : /tmp/jiritsu/Cam_AdjustGuide_Files/Res_Files/RES_CC_AWB58_CHK_GET_PARAM.bin
00114966 : /tmp/jiritsu/Cam_AdjustGuide_Files/Res_Files/RES_CC_HUEGAIN32_GET_CORR.bin
001149b1 : /tmp/jiritsu/Cam_AdjustGuide_Files/Res_Files/RES_CC_HUEGAIN32_GET_PARAM.bin
001149fd : /tmp/jiritsu/Cam_AdjustGuide_Files/Res_Files/RES_CC_LMAT_GET_COLOR_CORR.bin
00114a49 : /tmp/jiritsu/Cam_AdjustGuide_Files/Res_Files/RES_CC_LMAT_GET_PARAM.bin
00114a90 : /tmp/jiritsu/Cam_AdjustGuide_Files/Res_Files/RES_CC_LMAT_GET_PARAM_COLOR.bin
00114add : /tmp/jiritsu/Cam_AdjustGuide_Files/Res_Files/RES_CC_LMAT_GET_PARAM_SHD.bin
00114b28 : /tmp/jiritsu/Cam_AdjustGuide_Files/Res_Files/RES_CC_LMAT_GET_MINIRAW_COLOR_CORR.bin
00114b7c : /tmp/jiritsu/Cam_AdjustGuide_Files/Res_Files/RES_CC_AWB32_GET_CORR.bin
00114bc3 : /tmp/jiritsu/Cam_AdjustGuide_Files/Res_Files/RES_CC_AWB58_GET_CORR.bin
0013200f : @JIRITSU_MODE
00132057 : @JIRITSU_MOUNT
0013209f : @JIRITSU_FORMAT
001320e7 : @JIRITSU_START
0013212f : @JIRITSU_DEBUG
00132177 : @JIRITSU_FIRMUP
001321bf : @JIRITSU_SET_FILE
00132207 : @JIRITSU_GET_FILE
0013224e : 	@JIRITSU_FILE_DELETE
00132296 : 
@JIRITSU_GET_FILELIST
001322df : @JIRITSU_GET_FILE_HASH
00132327 : @JIRITSU_COMPARE_MEDIA
0013236e : 
@JIRITSU_GET_VERSION
001323b7 : @JIRITSU_FACTORY
001323ff : @JIRITSU_SET_FILE_PATH
00132447 : @JIRITSU_SET_FILE2
0013248f : @JIRITSU_GET_FILE2
001324d7 : @JIRITSU_FILE_DELETE2
00132520 : JIRITSU_TEST_UI_VIEW
00132568 : JIRITSU_PARSER_CONTROL
00136716 : [JIT] jiritsu_thread create B. 
0013674f : [JIT] jiritsu_thread create E. 
001367a7 : waiting IM_Jiritsu to exit
00136813 : /tmp/jiritsu/ramdsk_libJit
00136900 : /tmp/jiritsu/jinit
00136913 : libJit.so crashed.
00136a00 : /tmp/jiritsu/ramdsk_libJit/libJit.so
00136a25 : libJit.so copy error.
00136c8e : Jiritsu load error.[Emergency]
00136d22 : Jiritsu load error.
00137247 : /tmp/jiritsu/mediainfo.txt
001376dc : N10libJiritsu19FileAccessExceptionE
00137715 : SenserCommandIf
00137725 : jiritsu team

==================================================
DECOMPILATION OF KEY FUNCTIONS

--------------------------------------------------
FUNCTION: cmd_high_capacity_send_file @ 0010b8ac

int cmd_high_capacity_send_file(char *param_1)

{
  uint uVar1;
  int iVar2;
  DmmMgr *pDVar3;
  
  pDVar3 = DAT_0014bc50;
  if (*param_1 == '\x01') {
    if (DAT_0014bc50 != (DmmMgr *)0x0) {
      DmmMgr::~DmmMgr(DAT_0014bc50);
      operator_delete(pDVar3);
    }
    uVar1 = DmmMgr::CheckUnitType((ulong)(uint)(*(int *)(param_1 + 4) << 1));
    pDVar3 = operator_new(0x20);
                    /* try { // try from 0010b920 to 0010b923 has its CatchHandler @ 0010b9f4 */
    DmmMgr::DmmMgr(pDVar3,uVar1);
    iVar2 = *(int *)(pDVar3 + 0x1c);
    if (iVar2 == 0) {
      iVar2 = 0x10;
    }
    DAT_0014bc50 = pDVar3;
  }
  else {
    if (*param_1 == '\x04') {
      switch(*(undefined2 *)(param_1 + 0x26)) {
      case 6:
        adj_cmd_set_firm(param_1,DAT_0014bc50);
        break;
      case 7:
        adj_cmd_set_file(param_1,DAT_0014bc50);
        break;
      case 0xc:
        adj_cmd_compare_media(param_1);
        break;
      case 0xf:
        adj_cmd_set_file_path(param_1,DAT_0014bc50);
        break;
      case 0x10:
        adj_cmd_set_file2(param_1,DAT_0014bc50);
      }
    }
    else {
      packet_set_error(param_1,0xffffff80,0);
    }
    if (DAT_0014bc50 == (DmmMgr *)0x0) {
      iVar2 = 0;
    }
    else {
      DmmMgr::dmm_free(DAT_0014bc50);
      pDVar3 = DAT_0014bc50;
      iVar2 = *(int *)(DAT_0014bc50 + 0x1c);
      if (iVar2 == 0) {
        DmmMgr::~DmmMgr(DAT_0014bc50);
        operator_delete(pDVar3);
        DAT_0014bc50 = (DmmMgr *)0x0;
      }
    }
  }
  return iVar2;
}



--------------------------------------------------
FUNCTION: cmd_high_capacity_get_file @ 0010bdf8

int cmd_high_capacity_get_file(OsalPacket *param_1)

{
  OsalPacket OVar1;
  uint uVar2;
  int iVar3;
  DmmMgr *pDVar4;
  int iVar5;
  
  pDVar4 = DAT_0014bc50;
  OVar1 = *param_1;
  if (OVar1 != (OsalPacket)0x4) {
    if (OVar1 == (OsalPacket)0x10) {
      DmmMgr::dmm_free(DAT_0014bc50);
      pDVar4 = DAT_0014bc50;
      if (*(int *)(DAT_0014bc50 + 0x1c) == 0) {
        DmmMgr::~DmmMgr(DAT_0014bc50);
        operator_delete(pDVar4);
        DAT_0014bc50 = (DmmMgr *)0x0;
        return 0x12;
      }
      return *(int *)(DAT_0014bc50 + 0x1c);
    }
    if (OVar1 != (OsalPacket)0x1) {
      packet_set_error(param_1,0xffffff80,0);
      return 0;
    }
    if (DAT_0014bc50 != (DmmMgr *)0x0) {
      DmmMgr::~DmmMgr(DAT_0014bc50);
      operator_delete(pDVar4);
    }
    if (*(short *)(param_1 + 0x26) == 0x14) {
      pDVar4 = operator_new(0x20);
                    /* try { // try from 0010be60 to 0010be63 has its CatchHandler @ 0010c004 */
      DmmMgr::DmmMgr(pDVar4,0x3c8);
    }
    else {
      uVar2 = DmmMgr::CheckUnitType((ulong)(uint)(*(int *)(param_1 + 4) << 1));
      pDVar4 = operator_new(0x20);
                    /* try { // try from 0010be88 to 0010be8b has its CatchHandler @ 0010c018 */
      DmmMgr::DmmMgr(pDVar4,uVar2);
    }
    iVar3 = *(int *)(pDVar4 + 0x1c);
    if (iVar3 == 0) {
      iVar3 = 0x10;
    }
    DAT_0014bc50 = pDVar4;
    return iVar3;
  }
  switch(*(undefined2 *)(param_1 + 0x26)) {
  case 8:
    iVar3 = adj_cmd_get_file(param_1,DAT_0014bc50,PTR_g_raw_res_size_0014afa8);
    break;
  default:
    goto switchD_0010bedc_caseD_9;
  case 10:
    iVar3 = adj_cmd_get_file_list(param_1,DAT_0014bc50,PTR_g_raw_res_size_0014afa8);
    break;
  case 0xb:
    iVar3 = adj_cmd_get_file_hash(param_1,DAT_0014bc50,PTR_g_raw_res_size_0014afa8);
    break;
  case 0x11:
    iVar3 = adj_cmd_get_file2(param_1,DAT_0014bc50,PTR_g_raw_res_size_0014afa8);
    break;
  case 0x14:
    jiritsu_cpp_logrec(0x84,"JIRISTU_PARSER_CONTROL");
    iVar3 = Jiritsu::CParserControl::ExecuteSenserCommand
                      (param_1,DAT_0014bc50,(uint *)PTR_g_raw_res_size_0014afa8);
  }
  if (iVar3 < 0) {
    DmmMgr::dmm_free(DAT_0014bc50);
    pDVar4 = DAT_0014bc50;
    iVar5 = *(int *)(DAT_0014bc50 + 0x1c);
    if (*(int *)(DAT_0014bc50 + 0x1c) == 0) {
      DmmMgr::~DmmMgr(DAT_0014bc50);
      operator_delete(pDVar4);
      DAT_0014bc50 = (DmmMgr *)0x0;
      iVar5 = iVar3;
    }
  }
  else {
switchD_0010bedc_caseD_9:
    iVar5 = 0x11;
  }
  return iVar5;
}



--------------------------------------------------
FUNCTION: adj_cmd_set_file_path @ 00109570

void adj_cmd_set_file_path(long param_1,DmmMgr *param_2)

{
  byte *pbVar1;
  uint uVar2;
  uint uVar3;
  int iVar4;
  uint uVar5;
  void *__dest;
  long lVar6;
  
  uVar5 = *(uint *)(param_1 + 0x20);
  if (uVar5 - 2 < 0x200) {
    uVar2 = uVar5 - 1;
    uVar3 = DmmMgr::CheckUnitType((ulong)uVar2);
    iVar4 = DmmMgr::dmm_alloc(param_2,uVar3);
    if (iVar4 != 0) {
      uVar5 = 0x15;
      goto LAB_00109670;
    }
    if (*(char *)(param_1 + 0x28) == '\0') {
      lVar6 = *(long *)(*(long *)param_2 + 8);
      if (DAT_0014b848 != (void *)0x0) {
        free(DAT_0014b848);
      }
      __dest = calloc((ulong)uVar5,1);
      DAT_0014b848 = __dest;
      memcpy(__dest,(void *)(lVar6 + 1),(ulong)uVar2);
      lVar6 = 0;
      do {
        if (uVar2 <= (uint)lVar6) {
          uVar5 = 0;
          goto LAB_00109674;
        }
        if (*(char *)((long)__dest + lVar6) == '\\') {
          *(undefined1 *)((long)__dest + lVar6) = 0x2f;
        }
        pbVar1 = (byte *)((long)__dest + lVar6);
        lVar6 = lVar6 + 1;
      } while ((0x2c < *pbVar1) || ((0x100000002400U >> ((ulong)*pbVar1 & 0x3f) & 1) == 0));
      free(__dest);
      DAT_0014b848 = (void *)0x0;
    }
  }
  else {
    jiritsu_cpp_logrec(0x81,"adj_cmd_set_file_path: Request raw data size error.(max_size:%d)\n",
                       0x201);
  }
  uVar5 = 0x201;
LAB_00109670:
  uVar5 = uVar5 | 0x10000000;
LAB_00109674:
  *(uint *)(param_1 + 0x1c) = uVar5;
  return;
}



--------------------------------------------------
FUNCTION: adj_cmd_set_file @ 001098b4

ulong adj_cmd_set_file(long param_1,DmmMgr *param_2)

{
  uint uVar1;
  undefined *puVar2;
  int iVar3;
  uint uVar4;
  int iVar5;
  ulong uVar6;
  uchar *__s1;
  size_t sVar7;
  uint uVar8;
  void *__buf;
  ulong uVar9;
  long lVar10;
  glob_t local_d0 [2];
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  if (*(char *)(param_1 + 0x28) == '\0') {
    uVar8 = *(uint *)(param_1 + 0x20);
    uVar6 = sys_mount("/dev/nflasha6",&DAT_00113485);
    uVar9 = uVar6 & 0xffffffff;
    if ((int)uVar6 == 0) {
      __s1 = (uchar *)get_jiritsu_area_filename(*(undefined1 *)(param_1 + 0x29));
      if (((*__s1 == '\0') || (iVar3 = strcmp((char *)__s1,"/tmp/jiritsu/jit.log"), iVar3 == 0)) ||
         (iVar3 = strcmp((char *)__s1,"/tmp/jiritsu/history.txt"), iVar3 == 0)) goto LAB_001098f4;
      iVar3 = strcmp((char *)__s1,"/tmp/jiritsu/libJit.so");
      if (iVar3 == 0) {
        uVar6 = sys_file_chk_exist("/tmp/jbusy");
        uVar9 = uVar6 & 0xffffffff;
        if ((int)uVar6 == 0) {
          uVar8 = 0x11;
          goto LAB_001099bc;
        }
      }
      if (*(byte *)(param_1 + 0x2a) < 2) {
        glob("/tmp/jiritsu/*",0,(__errfunc *)0x0,local_d0);
        iVar3 = 0;
        for (uVar6 = 0; uVar6 < local_d0[0].gl_pathc; uVar6 = (ulong)((int)uVar6 + 1)) {
          iVar5 = FUN_00113148(local_d0[0].gl_pathv[uVar6]);
          if (iVar5 == 0) {
            iVar3 = iVar3 + (int)local_d0[1].gl_opendir;
          }
        }
        globfree(local_d0);
        uVar1 = uVar8 - 3;
        if (0x1800000U - iVar3 < uVar1) {
          jiritsu_cpp_logrec(0x81,"adj_cmd_set_file: file size over err size = %u",uVar1);
          uVar8 = 0xf;
        }
        else {
          uVar4 = DmmMgr::CheckUnitType
                            ((ulong)(uVar1 + (*(char *)(param_1 + 0x2a) == '\x01') * uVar1));
          iVar3 = DmmMgr::dmm_alloc(param_2,uVar4);
          if (iVar3 == 0) {
            lVar10 = *(long *)(*(long *)param_2 + 8);
            if (*(char *)(param_1 + 0x2a) == '\x01') {
              libCommuTalk(lVar10 + 3,lVar10 + (ulong)uVar8,uVar1);
            }
            uVar4 = open((char *)__s1,0x241,0x1ed);
            if ((int)uVar4 < 0) {
              jiritsu_cpp_logrec(0x81,"adj_cmd_set_file: open err fd_mem = %d",uVar4);
              sVar7 = strlen((char *)__s1);
              jiritsu_cppdump_logrec(0x84,"adj_cmd_set_file: file",__s1,(uint)sVar7);
              uVar8 = 8;
            }
            else {
              if (*(char *)(param_1 + 0x2a) == '\x01') {
                __buf = (void *)(lVar10 + (ulong)uVar8);
              }
              else {
                __buf = (void *)(lVar10 + 3);
              }
              uVar6 = write(uVar4,__buf,(ulong)uVar1);
              uVar9 = uVar6 & 0xffffffff;
              fsync(uVar4);
              close(uVar4);
              if ((uint)uVar6 == uVar1) {
                iVar3 = strcmp((char *)__s1,"/tmp/jiritsu/libJit.so");
                if (iVar3 == 0) {
                  jiritsu_cppdump_logrec
                            (0x84,"adj_cmd_set_file: file",(uchar *)"/tmp/jiritsu/libJit.so",0x16);
                  lVar10 = dlopen("/tmp/jiritsu/libJit.so",1);
                  if (lVar10 == 0) {
                    jiritsu_cppdump_logrec
                              (0x84,"adj_cmd_set_file: file",(uchar *)"/tmp/jiritsu/libJit.so",0x16)
                    ;
                    uVar8 = 0x10000000;
                    goto LAB_00109b10;
                  }
                  dlclose();
                }
                uVar8 = 0;
                goto LAB_00109b10;
              }
              jiritsu_cpp_logrec(0x81,"adj_cmd_set_file: write err fd_mem = %u",uVar1);
              uVar8 = 9;
            }
          }
          else {
            uVar8 = 0x15;
          }
        }
        goto LAB_001099bc;
      }
      goto LAB_001098f8;
    }
    uVar8 = 4;
  }
  else {
LAB_001098f4:
    uVar9 = 0;
LAB_001098f8:
    uVar8 = 0x201;
  }
LAB_001099bc:
  uVar8 = uVar8 | 0x10000000;
LAB_00109b10:
  puVar2 = PTR___stack_chk_guard_0014af90;
  *(uint *)(param_1 + 0x1c) = uVar8;
  if (local_8 - *(long *)puVar2 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(local_8 - *(long *)puVar2,0);
  }
  return uVar9;
}



--------------------------------------------------
FUNCTION: adj_cmd_set_file2 @ 0010a744

uint adj_cmd_set_file2(long param_1,DmmMgr *param_2)

{
  char cVar1;
  byte bVar2;
  uint uVar3;
  long *plVar4;
  uint uVar5;
  uint uVar6;
  int iVar7;
  uint uVar8;
  void *pvVar9;
  size_t sVar10;
  ulong uVar11;
  undefined *puVar12;
  long lVar13;
  ulong __n;
  long lVar14;
  CFileAccess aCStack_a48 [2104];
  uchar local_210 [520];
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  libJiritsu::CFileAccess::CFileAccess(aCStack_a48);
  memset(local_210,0,0x202);
  cVar1 = *(char *)(param_1 + 0x28);
  uVar6 = *(uint *)(param_1 + 0x20);
  uVar3 = uVar6 - 3;
  if (cVar1 == '\x01') {
    puVar12 = &DAT_00113754;
    *(undefined1 *)(param_1 + 0x29) = 0xff;
LAB_0010a83c:
    if ((((*(byte *)(param_1 + 0x2a) < 2) &&
         (get_access_filename(*(undefined1 *)(param_1 + 0x29),puVar12,local_210,0x202),
         local_210[0] != '\0')) &&
        (iVar7 = strcmp((char *)local_210,"/tmp/jiritsu/jit.log"), iVar7 != 0)) &&
       (iVar7 = strcmp((char *)local_210,"/tmp/jiritsu/history.txt"), iVar7 != 0)) {
      iVar7 = strcmp((char *)local_210,"/tmp/jiritsu/libJit.so");
      if (iVar7 == 0) {
        uVar5 = sys_file_chk_exist("/tmp/jbusy");
        if (uVar5 == 0) {
          uVar6 = 0x11;
          goto LAB_0010a7d8;
        }
      }
      else {
        uVar5 = 0;
      }
      if ((*(char *)(param_1 + 0x28) == '\0') &&
         (iVar7 = sys_get_dir_size(puVar12,1), 0x1800000U - iVar7 < uVar3)) {
        jiritsu_cpp_logrec(0x81,"adj_cmd_set_file2: file size over err size = %u",uVar3);
        uVar6 = 0xf;
      }
      else {
        iVar7 = sys_dir_create2(local_210);
        if (iVar7 == 0) {
          uVar8 = DmmMgr::CheckUnitType
                            ((ulong)(uVar3 + (*(char *)(param_1 + 0x2a) == '\x01') * uVar3));
          iVar7 = DmmMgr::dmm_alloc(param_2,uVar8);
          if (iVar7 != 0) goto LAB_0010ab70;
          lVar13 = *(long *)(*(long *)param_2 + 8);
          if (*(char *)(param_1 + 0x2a) == '\x01') {
            libCommuTalk(lVar13 + 3,lVar13 + (ulong)uVar6,uVar3);
          }
          uVar5 = libJiritsu::CFileAccess::open(aCStack_a48,(char *)local_210,0x241);
          if ((int)uVar5 < 0) {
            jiritsu_cpp_logrec(0x81,"adj_cmd_set_file2: open err ret = %d",uVar5);
            sVar10 = strlen((char *)local_210);
            jiritsu_cppdump_logrec(0x84,"adj_cmd_set_file2: file",local_210,(uint)sVar10);
            uVar6 = 8;
          }
          else {
            if (*(char *)(param_1 + 0x2a) == '\x01') {
              pvVar9 = (void *)(lVar13 + (ulong)uVar6);
            }
            else {
              pvVar9 = (void *)(lVar13 + 3);
            }
            uVar5 = libJiritsu::CFileAccess::write(aCStack_a48,pvVar9,(ulong)uVar3);
            libJiritsu::CFileAccess::fsync(aCStack_a48);
            libJiritsu::CFileAccess::close(aCStack_a48);
            if (uVar5 == uVar3) {
              iVar7 = strcmp((char *)local_210,"/tmp/jiritsu/libJit.so");
              if (iVar7 == 0) {
                jiritsu_cppdump_logrec
                          (0x84,"adj_cmd_set_file2: file",(uchar *)"/tmp/jiritsu/libJit.so",0x16);
                lVar13 = dlopen("/tmp/jiritsu/libJit.so",1);
                if (lVar13 == 0) {
                  jiritsu_cppdump_logrec
                            (0x84,"adj_cmd_set_file2: file",(uchar *)"/tmp/jiritsu/libJit.so",0x16);
                  uVar6 = 0x10000000;
                  goto LAB_0010a7dc;
                }
                dlclose();
              }
              goto LAB_0010a94c;
            }
            jiritsu_cpp_logrec(0x81,"adj_cmd_set_file2: write err fd_mem = %d",uVar5);
            uVar6 = 9;
          }
        }
        else {
          jiritsu_cpp_logrec(0x81,"adj_cmd_set_file2: directory create error.");
          uVar6 = 0x1c;
        }
      }
    }
    else {
LAB_0010a7d0:
      uVar5 = 0;
      uVar6 = 0x201;
    }
  }
  else if (cVar1 == -1) {
    __n = (ulong)uVar3;
    uVar6 = DmmMgr::CheckUnitType(__n);
    iVar7 = DmmMgr::dmm_alloc(param_2,uVar6);
    if (iVar7 == 0) {
      bVar2 = *(byte *)(param_1 + 0x2a);
      if (0x500000 < uVar3 || 0x11 < bVar2) goto LAB_0010a7d0;
      if (*DAT_0014bc58 == 0) {
        uVar6 = 0x106;
        uVar5 = 0;
        goto LAB_0010a7d8;
      }
      uVar11 = (ulong)*(byte *)(param_1 + 0x29);
      lVar14 = *(long *)(*(long *)param_2 + 8);
      lVar13 = *DAT_0014bc58 + (ulong)*(byte *)(param_1 + 0x29) * 8;
      pvVar9 = *(void **)(lVar13 + 0x28);
      if (pvVar9 == (void *)0x0) {
LAB_0010a8f0:
        lVar13 = *DAT_0014bc58;
        pvVar9 = operator_new__(__n);
        *(void **)(lVar13 + uVar11 * 8 + 0x28) = pvVar9;
        *(ulong *)(*DAT_0014bc58 + uVar11 * 8 + 0x1028) = __n;
      }
      else if (*(ulong *)(lVar13 + 0x1028) < __n) {
        operator_delete__(pvVar9);
        *(undefined8 *)(*DAT_0014bc58 + uVar11 * 8 + 0x28) = 0;
        goto LAB_0010a8f0;
      }
      plVar4 = DAT_0014bc58;
      memcpy(*(void **)(*DAT_0014bc58 + uVar11 * 8 + 0x28),(void *)(lVar14 + 3),__n);
      *(uint *)(*plVar4 + uVar11 * 4 + 0xc28) = uVar3;
      *(uint *)(*plVar4 + uVar11 * 4 + 0x828) = (uint)bVar2;
      uVar5 = 0;
LAB_0010a94c:
      uVar6 = 0;
      goto LAB_0010a7dc;
    }
    uVar5 = 0;
LAB_0010ab70:
    uVar6 = 0x15;
  }
  else {
    if ((cVar1 != '\0') || (*(char *)(param_1 + 0x29) == '\x02')) goto LAB_0010a7d0;
                    /* try { // try from 0010a82c to 0010ab57 has its CatchHandler @ 0010aba8 */
    uVar5 = sys_mount("/dev/nflasha6",&DAT_00113485);
    if (uVar5 == 0) {
      puVar12 = &DAT_00113485;
      goto LAB_0010a83c;
    }
    uVar6 = 4;
  }
LAB_0010a7d8:
  uVar6 = uVar6 | 0x10000000;
LAB_0010a7dc:
  if (DAT_0014b848 != (void *)0x0) {
    free(DAT_0014b848);
    DAT_0014b848 = (void *)0x0;
  }
  *(uint *)(param_1 + 0x1c) = uVar6;
  libJiritsu::CFileAccess::close(aCStack_a48);
  if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(PTR___stack_chk_guard_0014af90,
                     local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
  }
  return uVar5;
}



--------------------------------------------------
FUNCTION: adj_cmd_get_file @ 00109bd8

undefined8 adj_cmd_get_file(long param_1,DmmMgr *param_2,int *param_3)

{
  int iVar1;
  uint uVar2;
  uchar *__s;
  size_t sVar3;
  uint *puVar4;
  uint *puVar5;
  uint uVar6;
  tag_FILE_INFO atStack_2070 [2080];
  ulong local_1850;
  CFileAccess aCStack_1848 [2104];
  uchar local_1010 [4104];
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  libJiritsu::CFileAccess::CFileAccess(aCStack_1848);
  puVar5 = *(uint **)(*(long *)param_2 + 8);
  local_1010[0] = '\0';
  local_1010[1] = '\0';
  local_1010[2] = '\0';
  local_1010[3] = '\0';
  local_1010[4] = '\0';
  local_1010[5] = '\0';
  local_1010[6] = '\0';
  local_1010[7] = '\0';
  local_1010[8] = '\0';
  local_1010[9] = '\0';
  local_1010[10] = '\0';
  local_1010[0xb] = '\0';
  local_1010[0xc] = '\0';
  local_1010[0xd] = '\0';
  local_1010[0xe] = '\0';
  local_1010[0xf] = '\0';
  memset(local_1010 + 0x10,0,0xff1);
  *(undefined4 *)(param_1 + 0x18) = 4;
  *param_3 = 4;
  if (*(char *)(param_1 + 0x28) == '\0') {
                    /* try { // try from 00109c80 to 00109e6b has its CatchHandler @ 00109ed8 */
    iVar1 = sys_mount("/dev/nflasha6",&DAT_00113485);
    if (iVar1 != 0) {
      uVar2 = 4;
      goto LAB_00109ea8;
    }
    __s = (uchar *)get_jiritsu_area_filename(*(undefined1 *)(param_1 + 0x29));
    if (*__s != '\0') goto LAB_00109c9c;
LAB_00109c68:
    uVar2 = 0x201;
  }
  else {
    if (*(char *)(param_1 + 0x28) != '\x01') goto LAB_00109c68;
    __s = local_1010;
    sVar3 = strlen((char *)__s);
    __strncat_chk(__s,&DAT_00113754,0x1000 - sVar3,0x1001);
    sVar3 = strlen((char *)__s);
    uVar2 = *(int *)(param_1 + 0x20) - 3;
    if ((0x1001 - sVar3 < (ulong)uVar2) || (1 < uVar2)) {
      jiritsu_cpp_logrec(0x81,"adj_cmd_get_file: set file path len over");
      uVar2 = 0xf;
    }
    else {
      memcpy(__s + sVar3,(void *)(param_1 + 0x2b),(ulong)uVar2);
LAB_00109c9c:
      if (1 < *(byte *)(param_1 + 0x2a)) goto LAB_00109c68;
      iVar1 = libJiritsu::CFileAccess::stat((char *)__s,atStack_2070);
      if (iVar1 == 0) {
        uVar6 = (uint)local_1850;
        *(uint *)(param_1 + 0x18) = *(int *)(param_1 + 0x18) + uVar6;
        uVar2 = DmmMgr::CheckUnitType
                          ((ulong)(uVar6 + 4 +
                                  (uint)(*(char *)(param_1 + 0x2a) == '\x01') * (uVar6 + 4)));
        iVar1 = DmmMgr::dmm_alloc(param_2,uVar2);
        if (iVar1 == 0) {
          puVar5 = *(uint **)(*(long *)param_2 + 8);
          iVar1 = libJiritsu::CFileAccess::open(aCStack_1848,(char *)__s,0);
          if (iVar1 < 0) {
            jiritsu_cpp_logrec(0x81,"adj_cmd_get_file: open err");
            sVar3 = strlen((char *)__s);
            jiritsu_cppdump_logrec(0x84,"adj_cmd_get_file: file",__s,(uint)sVar3);
            uVar2 = 8;
          }
          else {
            if (*(char *)(param_1 + 0x2a) == '\x01') {
              puVar4 = (uint *)((long)puVar5 + (ulong)(uVar6 + 8));
            }
            else {
              puVar4 = puVar5 + 1;
            }
            uVar2 = libJiritsu::CFileAccess::read(aCStack_1848,puVar4,local_1850 & 0xffffffff);
            libJiritsu::CFileAccess::fsync(aCStack_1848);
            libJiritsu::CFileAccess::close(aCStack_1848);
            if (uVar2 == uVar6) {
              if (*(char *)(param_1 + 0x2a) == '\x01') {
                libCommuTalk((long)puVar5 + (ulong)(uVar6 + 8),puVar5 + 1,local_1850 & 0xffffffff);
              }
              uVar2 = 0;
              *param_3 = *param_3 + uVar6;
              goto LAB_00109e7c;
            }
            jiritsu_cpp_logrec(0x81,"adj_cmd_get_file: write err fd_mem = %d",uVar2);
            uVar2 = 10;
          }
        }
        else {
          uVar2 = 0x15;
        }
      }
      else {
        sVar3 = strlen((char *)__s);
        jiritsu_cppdump_logrec(0x84,"adj_cmd_get_file: file non-existent",__s,(uint)sVar3);
        uVar2 = 6;
      }
    }
  }
LAB_00109ea8:
  uVar2 = uVar2 | 0x10000000;
LAB_00109e7c:
  *puVar5 = uVar2;
  libJiritsu::CFileAccess::close(aCStack_1848);
  if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
  }
  return 0;
}



--------------------------------------------------
FUNCTION: adj_cmd_get_file2 @ 0010a050

undefined8 adj_cmd_get_file2(long param_1,DmmMgr *param_2,int *param_3)

{
  char cVar1;
  long *plVar2;
  int iVar3;
  uint uVar4;
  uint uVar5;
  long lVar6;
  ulong uVar7;
  size_t sVar8;
  undefined *puVar9;
  uint *puVar10;
  uint uVar11;
  uint *__s;
  void *__src;
  CFileAccess aCStack_2078 [2104];
  CFileAccess aCStack_1840 [2080];
  ulong local_1020;
  uchar local_1008 [4096];
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  libJiritsu::CFileAccess::CFileAccess(aCStack_2078);
  __s = *(uint **)(*(long *)param_2 + 8);
  memset(local_1008,0,0x1000);
  *(undefined4 *)(param_1 + 0x18) = 4;
  *param_3 = 4;
  cVar1 = *(char *)(param_1 + 0x28);
  if (cVar1 == '\x01') {
    puVar9 = &DAT_00113754;
    *(undefined1 *)(param_1 + 0x29) = 0xff;
LAB_0010a110:
    if ((*(byte *)(param_1 + 0x2a) < 2) &&
       (get_access_filename(*(undefined1 *)(param_1 + 0x29),puVar9,local_1008,0x1000),
       plVar2 = DAT_0014bc58, local_1008[0] != '\0')) {
      if (*(short *)(param_1 + 0x28) == 0x300) {
        lVar6 = *DAT_0014bc58;
        if (((lVar6 != 0) && (*(long *)(lVar6 + 0x1828) != 0)) && (*(long *)(lVar6 + 0x1830) != 0))
        {
          libJiritsu::CFileAccess::CFileAccess(aCStack_1840);
                    /* try { // try from 0010a244 to 0010a28b has its CatchHandler @ 0010a460 */
          iVar3 = libJiritsu::CFileAccess::open(aCStack_1840,(char *)(*plVar2 + 0x1840),0x441);
          if (-1 < iVar3) {
            uVar7 = libJiritsu::CFileAccess::write
                              (aCStack_1840,*(void **)(*DAT_0014bc58 + 0x1828),
                               *(ulong *)(*DAT_0014bc58 + 0x1830));
            if (*(ulong *)(*DAT_0014bc58 + 0x1830) == (uVar7 & 0xffffffff)) {
              *(undefined8 *)(*DAT_0014bc58 + 0x1830) = 0;
            }
            libJiritsu::CFileAccess::fsync(aCStack_1840);
            libJiritsu::CFileAccess::close(aCStack_1840);
            sync();
            snprintf((char *)local_1008,0x1000,"%s",(char *)(*DAT_0014bc58 + 0x1840));
          }
          libJiritsu::CFileAccess::close(aCStack_1840);
        }
      }
                    /* try { // try from 0010a2c4 to 0010a417 has its CatchHandler @ 0010a47c */
      iVar3 = libJiritsu::CFileAccess::stat((char *)local_1008,(tag_FILE_INFO *)aCStack_1840);
      if (iVar3 < 0) {
        sVar8 = strlen((char *)local_1008);
        jiritsu_cppdump_logrec(0x84,"adj_cmd_get_file: file non-existent",local_1008,(uint)sVar8);
        uVar11 = 6;
      }
      else {
        uVar4 = (uint)local_1020;
        *(uint *)(param_1 + 0x18) = *(int *)(param_1 + 0x18) + uVar4;
        uVar7 = (ulong)(uVar4 + 4 + (uint)(*(char *)(param_1 + 0x2a) == '\x01') * (uVar4 + 4));
        uVar5 = DmmMgr::CheckUnitType(uVar7);
        iVar3 = DmmMgr::dmm_alloc(param_2,uVar5);
        if (iVar3 == 0) {
          __s = *(uint **)(*(long *)param_2 + 8);
          memset(__s,0,uVar7);
          uVar5 = libJiritsu::CFileAccess::open(aCStack_2078,(char *)local_1008,0);
          if ((int)uVar5 < 0) {
            jiritsu_cpp_logrec(0x81,"adj_cmd_get_file: open err fd_mem = %d",uVar5);
            sVar8 = strlen((char *)local_1008);
            jiritsu_cppdump_logrec(0x84,"adj_cmd_get_file: file",local_1008,(uint)sVar8);
            goto LAB_0010a450;
          }
          if (*(char *)(param_1 + 0x2a) == '\x01') {
            puVar10 = (uint *)((long)__s + (ulong)(uVar4 + 8));
          }
          else {
            puVar10 = __s + 1;
          }
          uVar5 = libJiritsu::CFileAccess::read(aCStack_2078,puVar10,local_1020 & 0xffffffff);
          libJiritsu::CFileAccess::fsync(aCStack_2078);
          libJiritsu::CFileAccess::close(aCStack_2078);
          if (uVar5 == uVar4) {
            if (*(char *)(param_1 + 0x2a) == '\x01') {
              libCommuTalk((long)__s + (ulong)(uVar4 + 8),__s + 1,local_1020 & 0xffffffff);
            }
            uVar11 = 0;
            *param_3 = *param_3 + uVar4;
            goto LAB_0010a1b0;
          }
          jiritsu_cpp_logrec(0x81,"adj_cmd_get_file: read err fd_mem = %d",uVar5);
          uVar11 = 10;
        }
        else {
LAB_0010a448:
          uVar11 = 0x15;
        }
      }
    }
    else {
LAB_0010a438:
      uVar11 = 0x201;
    }
  }
  else if (cVar1 == -1) {
    lVar6 = *DAT_0014bc58;
    if (lVar6 != 0) {
      __src = *(void **)(lVar6 + (ulong)*(byte *)(param_1 + 0x29) * 8 + 0x28);
      if (__src != (void *)0x0) {
        lVar6 = lVar6 + (ulong)*(byte *)(param_1 + 0x29) * 4;
        uVar5 = *(uint *)(lVar6 + 0xc28);
        uVar11 = *(uint *)(lVar6 + 0x828);
        uVar4 = DmmMgr::CheckUnitType((ulong)uVar5);
        iVar3 = DmmMgr::dmm_alloc(param_2,uVar4);
        if (iVar3 == 0) {
          __s = *(uint **)(*(long *)param_2 + 8);
          memcpy(__s + 1,__src,(long)(int)uVar5);
          *param_3 = *param_3 + uVar5;
          goto LAB_0010a1b0;
        }
        goto LAB_0010a448;
      }
    }
LAB_0010a450:
    uVar11 = 8;
  }
  else {
    if ((cVar1 != '\0') || ((*(byte *)(param_1 + 0x29) & 0xfd) == 0)) goto LAB_0010a438;
                    /* try { // try from 0010a104 to 0010a187 has its CatchHandler @ 0010a47c */
    iVar3 = sys_mount("/dev/nflasha6",&DAT_00113485);
    if (iVar3 == 0) {
      puVar9 = &DAT_00113485;
      goto LAB_0010a110;
    }
    uVar11 = 4;
  }
  uVar11 = uVar11 | 0x10000000;
LAB_0010a1b0:
  *__s = uVar11;
  if (DAT_0014b848 != (void *)0x0) {
    free(DAT_0014b848);
    DAT_0014b848 = (void *)0x0;
  }
  libJiritsu::CFileAccess::close(aCStack_2078);
  if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
  }
  return 0;
}



--------------------------------------------------
FUNCTION: adj_cmd_get_file_hash @ 0010ba60

undefined8 adj_cmd_get_file_hash(long param_1,DmmMgr *param_2,int *param_3)

{
  int iVar1;
  uint uVar2;
  uchar *__s1;
  size_t sVar3;
  uint *puVar4;
  uint *__s;
  uint uVar5;
  ulong uVar6;
  tag_FILE_INFO atStack_2080 [2080];
  ulong local_1860;
  CFileAccess aCStack_1858 [2104];
  undefined8 local_1020;
  undefined8 uStack_1018;
  uchar local_1010 [4104];
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  libJiritsu::CFileAccess::CFileAccess(aCStack_1858);
  __s = *(uint **)(*(long *)param_2 + 8);
  local_1010[0] = '\0';
  local_1010[1] = '\0';
  local_1010[2] = '\0';
  local_1010[3] = '\0';
  local_1010[4] = '\0';
  local_1010[5] = '\0';
  local_1010[6] = '\0';
  local_1010[7] = '\0';
  local_1010[8] = '\0';
  local_1010[9] = '\0';
  local_1010[10] = '\0';
  local_1010[0xb] = '\0';
  local_1010[0xc] = '\0';
  local_1010[0xd] = '\0';
  local_1010[0xe] = '\0';
  local_1010[0xf] = '\0';
  memset(local_1010 + 0x10,0,0xff1);
  *(undefined4 *)(param_1 + 0x18) = 4;
  *param_3 = 4;
  if (*(char *)(param_1 + 0x28) == '\0') {
                    /* try { // try from 0010bb08 to 0010bd5b has its CatchHandler @ 0010bdbc */
    iVar1 = sys_mount("/dev/nflasha6",&DAT_00113485);
    if (iVar1 != 0) {
      uVar2 = 4;
      goto LAB_0010bd8c;
    }
    __s1 = (uchar *)get_jiritsu_area_filename(*(undefined1 *)(param_1 + 0x29));
    if (((*__s1 != '\0') && (iVar1 = strcmp((char *)__s1,"/tmp/jiritsu/jit.log"), iVar1 != 0)) &&
       (iVar1 = strcmp((char *)__s1,"/tmp/jiritsu/history.txt"), iVar1 != 0)) goto LAB_0010bb48;
LAB_0010baf0:
    uVar2 = 0x201;
  }
  else {
    if (*(char *)(param_1 + 0x28) != '\x01') goto LAB_0010baf0;
    __s1 = local_1010;
    sVar3 = strlen((char *)__s1);
    __strncat_chk(__s1,&DAT_00113754,0x1000 - sVar3,0x1001);
    sVar3 = strlen((char *)__s1);
    uVar6 = (ulong)(*(int *)(param_1 + 0x20) - 3);
    if (0x1001 - sVar3 < uVar6) {
      jiritsu_cpp_logrec(0x81,"adj_cmd_get_file_hash: set file path len over");
      uVar2 = 0xf;
    }
    else {
      memcpy(__s1 + sVar3,(void *)(param_1 + 0x2b),uVar6);
LAB_0010bb48:
      if (1 < *(byte *)(param_1 + 0x2a)) goto LAB_0010baf0;
      iVar1 = libJiritsu::CFileAccess::stat((char *)__s1,atStack_2080);
      if (iVar1 == 0) {
        uVar5 = (uint)local_1860;
        uVar6 = (ulong)(uVar5 + (*(char *)(param_1 + 0x2a) == '\x01') * uVar5);
        uVar2 = DmmMgr::CheckUnitType(uVar6);
        iVar1 = DmmMgr::dmm_alloc(param_2,uVar2);
        if (iVar1 == 0) {
          __s = *(uint **)(*(long *)param_2 + 8);
          memset(__s,0,uVar6);
          uVar2 = libJiritsu::CFileAccess::open(aCStack_1858,(char *)__s1,0);
          if ((int)uVar2 < 0) {
            jiritsu_cpp_logrec(0x81,"adj_cmd_get_file_hash: open err ret = %d",uVar2);
            sVar3 = strlen((char *)__s1);
            jiritsu_cppdump_logrec(0x84,"adj_cmd_get_file_hash: file",__s1,(uint)sVar3);
            uVar2 = 8;
          }
          else {
            uVar6 = local_1860 & 0xffffffff;
            if (*(char *)(param_1 + 0x2a) == '\x01') {
              puVar4 = (uint *)((long)__s + uVar6);
            }
            else {
              puVar4 = __s;
            }
            uVar2 = libJiritsu::CFileAccess::read(aCStack_1858,puVar4,uVar6);
            libJiritsu::CFileAccess::fsync(aCStack_1858);
            libJiritsu::CFileAccess::close(aCStack_1858);
            if (uVar2 == uVar5) {
              if (*(char *)(param_1 + 0x2a) == '\x01') {
                libCommuTalk((long)__s + uVar6,__s,uVar6);
              }
              libCommuMD5(__s,local_1860 & 0xffffffff,&local_1020);
              memset(__s,0,uVar6);
              *(undefined8 *)(__s + 1) = local_1020;
              *(undefined8 *)(__s + 3) = uStack_1018;
              *param_3 = *param_3 + 0x10;
              dump_debug(&local_1020,0x10);
              uVar2 = 0;
              goto LAB_0010bd60;
            }
            jiritsu_cpp_logrec(0x81,"adj_cmd_get_file_hash: read err ret = %d",uVar2);
            uVar2 = 10;
          }
        }
        else {
          uVar2 = 0x15;
        }
      }
      else {
        sVar3 = strlen((char *)__s1);
        jiritsu_cppdump_logrec(0x84,"adj_cmd_get_file_hash: file non-existent",__s1,(uint)sVar3);
        uVar2 = 6;
      }
    }
  }
LAB_0010bd8c:
  uVar2 = uVar2 | 0x10000000;
LAB_0010bd60:
  *__s = uVar2;
  libJiritsu::CFileAccess::close(aCStack_1858);
  if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
  }
  return 0;
}



--------------------------------------------------
FUNCTION: get_access_filename @ 00109f14

char * get_access_filename(byte param_1,char *param_2,char *param_3,int param_4)

{
  int iVar1;
  size_t __n;
  char *__s2;
  char *pcVar2;
  size_t __n_00;
  
  __n_00 = (size_t)param_4;
  memset(param_3,0,__n_00);
  __s2 = DAT_0014b848;
  if (param_1 < 5) {
    switch(param_1) {
    case 1:
      __s2 = "/tmp/jiritsu/DIAC.csv";
      break;
    case 2:
      __s2 = "/tmp/jiritsu/libJit.so";
      break;
    case 3:
      __s2 = "/tmp/jiritsu/jit.log";
      break;
    case 4:
      __s2 = "/tmp/jiritsu/history.txt";
      break;
    default:
      __s2 = "/tmp/jiritsu/tmmc.jit";
    }
  }
  else {
    if (param_1 != 0xff) {
      return param_3;
    }
    if (DAT_0014b848 == (char *)0x0) {
      return param_3;
    }
    __n = strlen(param_2);
    iVar1 = strncmp(param_2,__s2,__n);
    if (iVar1 != 0) {
      if (*__s2 == '/') {
        pcVar2 = "%s%s";
      }
      else {
        pcVar2 = "%s/%s";
      }
      __snprintf_chk(param_3,__n_00,1,0xffffffffffffffff,pcVar2,param_2,__s2);
      return param_3;
    }
  }
  snprintf(param_3,__n_00,"%s",__s2);
  return param_3;
}



--------------------------------------------------
FUNCTION: get_jiritsu_area_filename @ 00109798

char * get_jiritsu_area_filename(char param_1)

{
  char *pcVar1;
  long lVar2;
  
  switch(param_1) {
  case '\0':
    pcVar1 = "/tmp/jiritsu/tmmc.jit";
    break;
  case '\x01':
    pcVar1 = "/tmp/jiritsu/DIAC.csv";
    break;
  case '\x02':
    pcVar1 = "/tmp/jiritsu/libJit.so";
    break;
  case '\x03':
    pcVar1 = "/tmp/jiritsu/jit.log";
    break;
  case '\x04':
    pcVar1 = "/tmp/jiritsu/history.txt";
    break;
  default:
    lVar2 = 0;
    do {
      if ((&DAT_0014aaf0)[lVar2 * 0x10] == param_1) {
        return (&PTR_s__tmp_jiritsu_Cam_AdjustGuide_Fil_0014aaf8)[(long)(int)lVar2 * 2];
      }
      lVar2 = lVar2 + 1;
    } while (lVar2 != 0x22);
    pcVar1 = "";
  }
  return pcVar1;
}



--------------------------------------------------
FUNCTION: jit_thread @ 0010c73c

/* IM_JIRITSU::CImJiritsu::jit_thread(void*) */

undefined8 __thiscall IM_JIRITSU::CImJiritsu::jit_thread(CImJiritsu *this,void *param_1)

{
  int *piVar1;
  char cVar2;
  uint uVar3;
  int iVar4;
  undefined4 uVar5;
  int iVar6;
  undefined8 uVar7;
  uchar *puVar8;
  size_t sVar9;
  code *pcVar10;
  long lVar11;
  FILE *pFVar12;
  char *pcVar13;
  int *local_2b90;
  undefined1 auStack_2b88 [48];
  long local_2b58;
  undefined1 auStack_2b08 [16];
  uint local_2af8;
  undefined1 auStack_2a88 [128];
  undefined1 auStack_2a08 [24];
  undefined4 local_29f0;
  undefined4 local_29e8;
  char acStack_11c8 [4544];
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  FUN_0010c2a4(0,"[JIT] jit_thread B. ");
  *(undefined4 *)(this + 8) = 2;
  jiritsu_cpp_logrec(0x84,"jit_thread:");
  jiritsu_cpp_logrec(0x84,"begin. qid=0x%08x",(uint)param_1);
  uVar7 = osal_thread_id();
  osal_set_cpu(uVar7,1);
  do {
    while( true ) {
      while( true ) {
        if (*(int *)(this + 8) == 7) {
          *(undefined4 *)(this + 8) = 10;
          FUN_0010c2a4(1,"[JIT] jit_thread E. ");
          if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
            __stack_chk_fail(PTR___stack_chk_guard_0014af90,
                             local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
          }
          return 0;
        }
        jiritsu_cpp_logrec(0x84,"rcv (qid:0x%x)",(uint)param_1);
        uVar3 = osal_rcv_msg_tmo((ulong)param_1 & 0xffffffff,&local_2b90,0xffffffff);
        piVar1 = local_2b90;
        if (uVar3 == 0) break;
        jiritsu_cpp_logrec(0x81,"rcv failed(%d).",uVar3);
      }
      *(undefined4 *)(this + 8) = 9;
      if (local_2b90 != (int *)0x0) break;
      jiritsu_cpp_logrec(0x81,"packet failed.");
    }
    iVar4 = *local_2b90;
    if (iVar4 == 2) {
      *(undefined4 *)(this + 8) = 0x19;
      memset(auStack_2a08,0,0x2a00);
      *(undefined1 **)this = auStack_2a08;
      strcpy(acStack_11c8,"/tmp/jiritsu/jit.log");
      local_29f0 = 1;
      local_29e8 = 0x20170213;
      FUN_0010c2a4(0,"[JIT] libJit_so method load RunScriptI B. ");
      pcVar10 = (code *)dlsym(*(undefined8 *)(this + 0x18),"RunScriptI");
      puVar8 = (uchar *)dlerror();
      if (puVar8 != (uchar *)0x0) {
        sVar9 = strlen((char *)puVar8);
        jiritsu_cppdump_logrec(0x81,"sym load err pErr",puVar8,(uint)sVar9);
        uVar5 = 0x1c;
        goto LAB_0010c960;
      }
      FUN_0010c2a4(1,"[JIT] libJit_so method load RunScriptI E. ");
      *(undefined4 *)(this + 8) = 0x1a;
      iVar4 = open("/tmp/jbusy",0x41,0x1ed);
      if (iVar4 < 0) {
        jiritsu_cpp_logrec(0x81,"jbusy oepn fail");
        uVar5 = 0x1b;
        goto LAB_0010c960;
      }
      close(iVar4);
      FUN_0010c2a4(0,"[JIT] libJit_so method run RunScriptI B. ");
      (*pcVar10)(*(undefined8 *)(this + 0x20),auStack_2a08,*(undefined8 *)(piVar1 + 6));
      unlink("/tmp/jbusy");
      *(undefined8 *)this = 0;
      puVar8 = *(uchar **)(piVar1 + 6);
      if (puVar8 == (uchar *)0x0) {
        puVar8 = "none";
      }
      sVar9 = strlen((char *)puVar8);
      jiritsu_cppdump_logrec(0x84,"run done Func",puVar8,(uint)sVar9);
      pcVar13 = "[JIT] libJit_so method run RunScriptI E. ";
      *(undefined4 *)(this + 8) = 0x1d;
LAB_0010cfd8:
      FUN_0010c2a4(1,pcVar13);
    }
    else {
      if (iVar4 == 3) {
        jiritsu_cpp_logrec(0x81,"exiting");
        release(this);
      }
      else {
        if (iVar4 != 1) {
          uVar5 = 2;
          goto LAB_0010c960;
        }
        FUN_0010c2a4(0,"[JIT] libJit_so load B. ");
        iVar4 = open("/tmp/jmode",0);
        if (iVar4 < 0) {
          pcVar13 = "jmode open fail.";
        }
        else {
          iVar6 = FUN_00113158(iVar4,auStack_2b88);
          if (iVar6 == 0) {
            close(iVar4);
            iVar4 = FUN_00113148(&DAT_00113485,auStack_2b08);
            if ((iVar4 != 0) || ((local_2af8 & 0xf000) != 0x4000)) {
              jiritsu_cppdump_logrec(0x81,"not dir","/tmp/jiritsu",0xc);
              uVar5 = 0xc;
              goto LAB_0010c960;
            }
            FUN_0010c2a4(0,"[JIT] sys_mount B. ");
            iVar4 = sys_mount("/dev/nflasha6",&DAT_00113485);
            if (iVar4 != 0) {
              jiritsu_cppdump_logrec(0x81,"mount dir","/tmp/jiritsu",0xc);
LAB_0010c980:
              uVar5 = 0xb;
              goto LAB_0010c960;
            }
            FUN_0010c2a4(1,"[JIT] sys_mount E. ");
            iVar4 = FUN_00113148("/tmp/jiritsu/jinit",auStack_2a88);
            if (iVar4 == 0) {
              pcVar13 = "libJit.so crashed.";
              goto LAB_0010c898;
            }
            release(this);
            iVar4 = sys_file_chk_exist("/tmp/jiritsu.bak.tar");
            if (iVar4 == 0) {
              iVar4 = sys_file_chk_exist("/tmp/jiritsu.bak.hash");
              if (iVar4 == 0) {
                jiritsu_cpp_logrec(0x84,"Recovery mode execute.");
                UI_PrintString(0,0x80ff00ff,"Recovery mode execute.");
                iVar4 = sys_tar_extract("/tmp/jiritsu.bak.tar",&DAT_00113485);
                if (iVar4 != 0) {
                  jiritsu_cpp_logrec(0x81,"Recovery file extract error. ");
                  UI_PrintString(0,0x80ff00ff,"Recovery error.(extract failed)");
                  uVar5 = 0x16;
                  goto LAB_0010c960;
                }
              }
              iVar4 = sys_file_remove("/tmp/jiritsu.bak.tar");
              iVar6 = sys_file_remove("/tmp/jiritsu.bak.hash");
              if (iVar4 + iVar6 != 0) {
                jiritsu_cpp_logrec(0x81,"Recovery file remove error.");
                UI_PrintString(0,0x80ff00ff,"Recovery error.(backup delete failed)");
                uVar5 = 0x17;
                goto LAB_0010c960;
              }
              UI_PrintString(0,0,"");
            }
            FUN_0010c2a4(0,"[JIT] ramdisk_mount B. ");
            iVar4 = ramdisk_mount("/tmp/jiritsu/ramdsk_libJit","size=5M");
            if (iVar4 != 0) {
              jiritsu_cpp_logrec(0x81,"RAM_DISK mount error.");
              goto LAB_0010c980;
            }
            FUN_0010c2a4(1,"[JIT] ramdisk_mount E. ");
            FUN_0010c2a4(0,"[JIT] libJit_so copy B. ");
            iVar4 = sys_file_copy(*(undefined8 *)(piVar1 + 2),"/tmp/jiritsu/ramdsk_libJit/libJit.so"
                                 );
            if (iVar4 == 0) {
              FUN_0010c2a4(1,"[JIT] libJit_so copy E. ");
              FUN_0010c2a4(1,"[JIT] libJit_so load E. ");
              FUN_0010c2a4(0,"[JIT] libJit_so dll open B. ");
              uVar7 = dlopen("/tmp/jiritsu/ramdsk_libJit/libJit.so",1);
              *(undefined8 *)(this + 0x18) = uVar7;
              puVar8 = (uchar *)dlerror();
              if (*(long *)(this + 0x18) == 0) {
                sVar9 = strlen((char *)puVar8);
                jiritsu_cppdump_logrec(0x81,"dlopen err pErr",puVar8,(uint)sVar9);
                uVar5 = 0x12;
              }
              else {
                FUN_0010c2a4(1,"[JIT] libJit_so dll open E. ");
                FUN_0010c2a4(0,"[JIT] libJit_so method load CreateScriptI B. ");
                pcVar10 = (code *)dlsym(*(undefined8 *)(this + 0x18),"CreateScriptI");
                puVar8 = (uchar *)dlerror();
                if (puVar8 == (uchar *)0x0) {
                  FUN_0010c2a4(1,"[JIT] libJit_so method load CreateScriptI E. ");
                  FUN_0010c2a4(0,"[JIT] libJit_so method run CreateScriptI B. ");
                  lVar11 = (*pcVar10)();
                  *(long *)(this + 0x20) = lVar11;
                  if (lVar11 == 0) {
                    jiritsu_cpp_logrec(0x81,"create fail");
                    uVar5 = 0x10;
                  }
                  else {
                    FUN_0010c2a4(1,"[JIT] libJit_so method run CreateScriptI E. ");
                    FUN_0010c2a4(0,"[JIT] libJit_so method load LoadScriptI B. ");
                    pcVar10 = (code *)dlsym(*(undefined8 *)(this + 0x18),"LoadScriptI");
                    puVar8 = (uchar *)dlerror();
                    if (puVar8 == (uchar *)0x0) {
                      FUN_0010c2a4(1,"[JIT] libJit_so method load LoadScriptI E. ");
                      if (1 < local_2b58) {
                        FUN_0010c2a4(0,"[JIT] jmode open B. ");
                        iVar4 = open("/tmp/jmode",0);
                        if (iVar4 < 0) {
                          jiritsu_cpp_logrec(0x81,"jmode open fail");
                          uVar5 = 0xf;
                          goto LAB_0010c960;
                        }
                        lVar11 = local_2b58;
                        if (0x40 < local_2b58) {
                          lVar11 = 0x40;
                        }
                        read(iVar4,this + 0x28,(long)(int)lVar11);
                        close(iVar4);
                        FUN_0010c2a4(1,"[JIT] jmode open E. ");
                      }
                      iVar4 = open("/tmp/jbusy",0);
                      if (-1 < iVar4) {
                        close(iVar4);
                      }
                      if ((this[0x2a] == (CImJiritsu)0x45) && (iVar4 != -1)) {
                        puVar8 = *(uchar **)(piVar1 + 2);
                        sVar9 = strlen((char *)puVar8);
                        jiritsu_cppdump_logrec(0x84,"load emergency file",puVar8,(uint)sVar9);
                        iVar4 = FUN_00113148("/tmp/jiritsu/tmmc.jit",auStack_2a08);
                        if (iVar4 == 0) {
                          cVar2 = (*pcVar10)(*(undefined8 *)(this + 0x20),"/tmp/jiritsu/tmmc.jit");
                          if (cVar2 != '\0') {
                            iVar4 = req(this,*(undefined4 *)(this + 0xc),2,
                                        "/tmp/jiritsu/ramdsk_libJit/libJit.so",
                                        "/tmp/jiritsu/tmmc.jit","_EMERGENCY()");
                            if (iVar4 == 0) goto LAB_0010cfe0;
                            pcVar13 = "send emergency run fail";
LAB_0010ce88:
                            jiritsu_cpp_logrec(0x81,pcVar13);
                            uVar5 = 0x18;
                            goto LAB_0010c960;
                          }
                          puVar8 = *(uchar **)(*(long *)(this + 0x20) + 0x38);
                          sVar9 = strlen((char *)puVar8);
                          jiritsu_cppdump_logrec(0x81,"load emergency err",puVar8,(uint)sVar9);
                          pFVar12 = fopen("/tmp/jiritsu/jit.log","a");
                          if (pFVar12 != (FILE *)0x0) {
                            pcVar13 = *(char **)(*(long *)(this + 0x20) + 0x38);
                            if (pcVar13 == (char *)0x0) {
                              pcVar13 = "";
                            }
                            __fprintf_chk(pFVar12,1,"jit_thread: load emergency error: %s\n",pcVar13
                                         );
                            fflush(pFVar12);
                            fclose(pFVar12);
                          }
                          UI_PrintString(0,0x800000ff,"Jiritsu load error.[Emergency]");
                          pcVar13 = (char *)0x0;
                          goto LAB_0010ce40;
                        }
                      }
                      else {
                        FUN_0010c2a4(0,"[JIT] libJit_so method run LoadScriptI B. ");
                        cVar2 = (*pcVar10)(*(undefined8 *)(this + 0x20),*(undefined8 *)(piVar1 + 4))
                        ;
                        if (cVar2 != '\0') {
                          if (this[0x28] == (CImJiritsu)0x4a) {
                            if (this[0x29] != (CImJiritsu)0x4a) {
                              unlink("/tmp/jmode");
                            }
                            pcVar13 = strchr((char *)(this + 0x28),0x3a);
                            if (pcVar13 != (char *)0x0) {
                              *(char **)(piVar1 + 6) = pcVar13 + 1;
                            }
                            iVar4 = req(this,*(undefined4 *)(this + 0xc),2,
                                        "/tmp/jiritsu/ramdsk_libJit/libJit.so",
                                        "/tmp/jiritsu/tmmc.jit",*(undefined8 *)(piVar1 + 6));
                            if (iVar4 != 0) {
                              pcVar13 = "send run fail";
                              goto LAB_0010ce88;
                            }
                          }
                          jiritsu_cpp_logrec(0x84,"load done");
                          pcVar13 = "[JIT] libJit_so method run LoadScriptI E. ";
                          *(undefined4 *)(this + 8) = 0xe;
                          goto LAB_0010cfd8;
                        }
                        pcVar13 = *(char **)(*(long *)(this + 0x20) + 0x38);
                        if ((uchar *)pcVar13 == (uchar *)0x0) {
                          pcVar13 = "unknown";
                        }
                        sVar9 = strlen(pcVar13);
                        jiritsu_cppdump_logrec(0x81,"load err",(uchar *)pcVar13,(uint)sVar9);
                        pFVar12 = fopen("/tmp/jiritsu/jit.log","a");
                        if (pFVar12 != (FILE *)0x0) {
                          __fprintf_chk(pFVar12,1,"jit_thread: load error: %s\n",pcVar13);
                          fflush(pFVar12);
                          fclose(pFVar12);
                        }
                        UI_PrintString(0,0x800000ff,"Jiritsu load error.");
LAB_0010ce40:
                        UI_PrintString(1,0x800000ff,"%s",pcVar13);
                      }
                      uVar5 = 0x11;
                    }
                    else {
                      sVar9 = strlen((char *)puVar8);
                      jiritsu_cppdump_logrec(0x81,"sym load err pErr",puVar8,(uint)sVar9);
                      uVar5 = 0x13;
                    }
                  }
                }
                else {
                  sVar9 = strlen((char *)puVar8);
                  jiritsu_cppdump_logrec(0x81,"sym create err pErr",puVar8,(uint)sVar9);
                  uVar5 = 0x14;
                }
              }
            }
            else {
              jiritsu_cpp_logrec(0x81,"libJit.so copy error.");
              uVar5 = 0x15;
            }
            goto LAB_0010c960;
          }
          pcVar13 = "not jmode";
        }
LAB_0010c898:
        jiritsu_cpp_logrec(0x84,pcVar13);
      }
      uVar5 = 7;
LAB_0010c960:
      *(undefined4 *)(this + 8) = uVar5;
    }
LAB_0010cfe0:
    osal_free_msg((ulong)param_1 & 0xffffffff,local_2b90);
  } while( true );
}



--------------------------------------------------
FUNCTION: req @ 0010c3d8

/* IM_JIRITSU::CImJiritsu::req(unsigned int, IM_JIRITSU::CImJiritsu::IMJ_REQUEST, char const*, char
   const*, char const*, unsigned int) */

int __thiscall
IM_JIRITSU::CImJiritsu::req
          (undefined8 param_1_00,int param_1,undefined4 param_3,undefined8 param_4,
          undefined8 param_5,undefined8 param_6,undefined4 param_7)

{
  int iVar1;
  undefined4 *local_10;
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  if (param_1 == 0) {
    iVar1 = -0x400;
  }
  else {
    iVar1 = osal_valloc_msg_wait(param_1,&local_10,0x20,1);
    if (iVar1 == 0) {
      osal_set_msg_src(local_10,param_7);
      if (local_10 == (undefined4 *)0x0) {
        local_10 = (undefined4 *)0x0;
      }
      else {
        *local_10 = param_3;
        *(undefined8 *)(local_10 + 2) = param_4;
        *(undefined8 *)(local_10 + 4) = param_5;
        *(undefined8 *)(local_10 + 6) = param_6;
        iVar1 = osal_snd_msg(param_1,local_10);
        if (iVar1 == 0) goto LAB_0010c45c;
      }
      osal_free_msg(param_1,local_10);
    }
  }
LAB_0010c45c:
  if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
  }
  return iVar1;
}



--------------------------------------------------
FUNCTION: ramdisk_mount @ 00109698

undefined4 ramdisk_mount(char *param_1,void *param_2)

{
  int iVar1;
  uint *puVar2;
  
  puVar2 = (uint *)__errno_location();
  *puVar2 = 0;
  iVar1 = sys_dir_create(param_1);
  if (iVar1 == 0) {
    iVar1 = mount("tmpfs",param_1,"tmpfs",0xc0ed0000,param_2);
    if (iVar1 == 0) {
      return 0;
    }
    jiritsu_cpp_logrec(0x81,"ramdisk_mount: ramdisk mount err errno = %d",*puVar2);
  }
  return 1;
}



--------------------------------------------------
FUNCTION: ramdisk_umount @ 00109710

bool ramdisk_umount(char *param_1,char param_2)

{
  bool bVar1;
  int iVar2;
  uint *puVar3;
  
  iVar2 = sys_file_chk_exist();
  if (iVar2 == 0) {
    if (param_2 == '\0') {
      iVar2 = umount(param_1);
    }
    else {
      iVar2 = umount2(param_1,2);
    }
    if (iVar2 != 0) {
      puVar3 = (uint *)__errno_location();
      if (*puVar3 != 0x16) {
        jiritsu_cpp_logrec(0x81,"ramdisk_unmount: ramdisk mount err errno = %d",*puVar3);
        return true;
      }
    }
    iVar2 = sys_dir_remove(param_1);
    bVar1 = iVar2 != 0;
  }
  else {
    bVar1 = false;
  }
  return bVar1;
}



--------------------------------------------------
FUNCTION: ~FileAccessException @ 0010f520

/* libJiritsu::FileAccessException::~FileAccessException() */

void __thiscall libJiritsu::FileAccessException::~FileAccessException(FileAccessException *this)

{
  *(undefined **)this = PTR_vtable_0014af78 + 0x10;
  std::runtime_error::~runtime_error((runtime_error *)this);
  return;
}



--------------------------------------------------
FUNCTION: jiritsu_cpp_logrec @ 00107360

/* jiritsu_cpp_logrec(unsigned char, char const*, unsigned int) */

void jiritsu_cpp_logrec(uchar param_1,char *param_2,uint param_3)

{
  undefined *puVar1;
  undefined8 local_38;
  char *local_30;
  uint *local_28;
  undefined8 local_20;
  uint local_18 [4];
  long local_8;
  
  puVar1 = PTR___stack_chk_guard_0014af90;
  local_38 = (ulong)CONCAT11(1,param_1);
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  local_28 = local_18;
  local_20 = 4;
  local_30 = param_2;
  local_18[0] = param_3;
  jiritsu_logrec(&local_38,param_2,param_3,0);
  if (local_8 - *(long *)puVar1 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(local_8 - *(long *)puVar1,0);
  }
  return;
}



--------------------------------------------------
FUNCTION: sys_file_copy @ 001079c8

uint sys_file_copy(char *param_1,char *param_2)

{
  int __fd;
  int iVar1;
  int *piVar2;
  ssize_t sVar3;
  uint uVar4;
  undefined1 auStack_1088 [16];
  uint local_1078;
  undefined1 auStack_1008 [4096];
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  __fd = open(param_1,0,0);
  if (__fd < 0) {
    uVar4 = 0x10000008;
  }
  else {
    iVar1 = FUN_00113158(__fd,auStack_1088);
    if (iVar1 == 0) {
      iVar1 = sys_dir_create2(param_2);
      if (iVar1 == 0) {
        iVar1 = open(param_2,0x241,(ulong)local_1078);
        if (iVar1 < 0) {
          uVar4 = 8;
        }
        else {
          piVar2 = __errno_location();
          *piVar2 = 0;
          do {
            sVar3 = read(__fd,auStack_1008,0x1000);
            if ((int)sVar3 < 1) {
              fsync(iVar1);
              uVar4 = 0;
              goto LAB_00107a8c;
            }
            sVar3 = write(iVar1,auStack_1008,(long)(int)sVar3);
          } while ((int)sVar3 != -1);
          uVar4 = 9;
        }
      }
      else {
        iVar1 = -1;
        uVar4 = 0xd;
      }
    }
    else {
      iVar1 = -1;
      uVar4 = 6;
    }
    uVar4 = uVar4 | 0x10000000;
LAB_00107a8c:
    close(__fd);
    if (-1 < iVar1) {
      close(iVar1);
    }
  }
  if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(PTR___stack_chk_guard_0014af90,
                     local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
  }
  return uVar4;
}



--------------------------------------------------
FUNCTION: cmd_jiritsu_get_version @ 00109218

undefined8 cmd_jiritsu_get_version(long param_1,ulong *param_2)

{
  undefined *puVar1;
  uint uVar2;
  uint uVar3;
  int *piVar4;
  ssize_t sVar5;
  size_t sVar6;
  undefined1 auStack_428 [16];
  char *local_418;
  undefined8 local_410;
  undefined8 uStack_408;
  undefined1 auStack_400 [1008];
  undefined1 local_10;
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  local_410 = 0;
  uStack_408 = 0;
  memset(auStack_400,0,0x3f1);
  *(undefined4 *)(param_1 + 0x18) = 4;
  *param_2 = 4;
  uVar2 = open("/tmp/jiritsu/ver.txt",0);
  if ((int)uVar2 < 0) {
    piVar4 = __errno_location();
    if (*piVar4 == 2) {
      jiritsu_cppdump_logrec
                (0x84,"cmd_jiritsu_get_version: file non-existent",(uchar *)"/tmp/jiritsu/ver.txt",
                 0x14);
      uVar3 = 6;
    }
    else {
      jiritsu_cpp_logrec(0x81,"cmd_jiritsu_get_version: open err fd_mem = %d",uVar2);
      jiritsu_cppdump_logrec
                (0x84,"cmd_jiritsu_get_version: file",(uchar *)"/tmp/jiritsu/ver.txt",0x14);
      uVar3 = 8;
    }
  }
  else {
    sVar5 = read(uVar2,&local_410,0x401);
    close(uVar2);
    if ((int)(uint)sVar5 < 0) {
      jiritsu_cpp_logrec(0x81,"cmd_jiritsu_get_version: read err fd_file = %d",(uint)sVar5);
      uVar3 = 10;
    }
    else {
      local_10 = 0;
      sys_split(&local_410,&DAT_0011383b,auStack_428,3);
      sVar6 = strlen(local_418);
      if ((int)sVar6 == 0) {
        jiritsu_cpp_logrec(0x81,"cmd_jiritsu_get_version: split err");
        uVar3 = 0x1a;
      }
      else {
        uVar2 = (int)sVar6 + 4;
        if (uVar2 < 0x131) {
          memset((void *)(param_1 + 0x1c),0,(ulong)uVar2);
          memcpy((void *)(param_1 + 0x20),local_418,sVar6 & 0xffffffff);
          uVar3 = 0;
          *param_2 = (ulong)uVar2;
          goto LAB_001092b8;
        }
        jiritsu_cpp_logrec(0x81,"cmd_jiritsu_get_version: Response DataSize over err SIZE = %d",
                           uVar2);
        uVar3 = 0xf;
      }
    }
  }
  uVar3 = uVar3 | 0x10000000;
LAB_001092b8:
  puVar1 = PTR___stack_chk_guard_0014af90;
  *(uint *)(param_1 + 0x1c) = uVar3;
  if (local_8 - *(long *)puVar1 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(local_8 - *(long *)puVar1,0);
  }
  return 0;
}



--------------------------------------------------
FUNCTION: adj_cmd_set_firm @ 0010b49c

uint adj_cmd_set_firm(long param_1,DmmMgr *param_2)

{
  uint uVar1;
  byte bVar2;
  uint uVar3;
  int iVar4;
  uint uVar5;
  uint __fd;
  int iVar6;
  ssize_t sVar7;
  uint *puVar8;
  char *pcVar9;
  void *__buf;
  long lVar10;
  undefined1 auStack_18 [16];
  long local_8;
  
  uVar1 = *(uint *)(param_1 + 0x20);
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  uVar3 = uVar1 - 1;
  if (uVar3 < 0x1800001) {
    bVar2 = *(byte *)(param_1 + 0x28);
    iVar4 = sys_file_chk_exist("/tmp/jbusy",0x1800000,0);
    if (iVar4 == 0) {
      uVar5 = 0x11;
      jiritsu_cpp_logrec(0x81,"jiritsu running");
    }
    else {
      iVar4 = sys_mount("/dev/nflasha6",&DAT_00113485);
      if (iVar4 == 0) {
        if ((bVar2 >> 1 & 1) != 0) {
          uVar5 = sys_tar_compress(&DAT_00113485,"/tmp/jiritsu.bak.tar");
          if (uVar5 == 0) {
            uVar5 = sys_file_md5hash("/tmp/jiritsu.bak.tar",auStack_18);
            if (uVar5 == 0) {
              uVar5 = sys_file_create3("/tmp/jiritsu.bak.hash",auStack_18,0x10);
              if (uVar5 == 0) goto LAB_0010b614;
              pcVar9 = "Recovery file hash file save error.";
            }
            else {
              pcVar9 = "Recovery file hash create error.";
            }
          }
          else {
            pcVar9 = "Recovery file compress error.";
          }
LAB_0010b59c:
          jiritsu_cpp_logrec(0x81,pcVar9);
          goto LAB_0010b5a4;
        }
LAB_0010b614:
        uVar5 = DmmMgr::CheckUnitType((ulong)(uVar3 + (bVar2 & 1) * uVar3));
        iVar4 = DmmMgr::dmm_alloc(param_2,uVar5);
        if (iVar4 == 0) {
          lVar10 = *(long *)(*(long *)param_2 + 8);
          __buf = (void *)(lVar10 + 1);
          sys_binary_md5hash(__buf,uVar3,auStack_18);
          uVar5 = sys_file_create3("/tmp/jiritsu/jiritsu.hash",auStack_18,0x10);
          if (uVar5 != 0) {
            pcVar9 = "Hash file create error.";
            goto LAB_0010b59c;
          }
          if ((bVar2 & 1) != 0) {
            libCommuTalk(__buf,lVar10 + (ulong)uVar1,uVar3);
          }
          iVar4 = ramdisk_mount("/tmp/jiritsu/ramdsk","size=5M");
          if (iVar4 != 0) goto LAB_0010b564;
          __fd = open("/tmp/jiritsu/ramdsk/jiritsu.dat",0x241,0x1ed);
          if ((int)__fd < 0) {
            jiritsu_cpp_logrec(0x81,"open err (fd_file = %d)",__fd);
            uVar5 = 8;
            jiritsu_cppdump_logrec
                      (0x81,"open err file = %s",(uchar *)"/tmp/jiritsu/ramdsk/jiritsu.dat",0x1f);
            ramdisk_umount("/tmp/jiritsu/ramdsk",1);
          }
          else {
            if ((bVar2 & 1) != 0) {
              __buf = (void *)(lVar10 + (ulong)uVar1);
            }
            sVar7 = write(__fd,__buf,(ulong)uVar3);
            fsync(__fd);
            close(__fd);
            if ((uint)sVar7 == uVar3) {
              iVar4 = sys_tar_extract("/tmp/jiritsu/ramdsk/jiritsu.dat",&DAT_00113485);
              if (iVar4 == 0) {
                iVar4 = ramdisk_umount("/tmp/jiritsu/ramdsk",1);
                if (iVar4 == 0) {
                  iVar4 = sys_file_remove("/tmp/jiritsu/jcount");
                  if (iVar4 == 0) {
                    iVar4 = sys_file_chk_exist("/tmp/jiritsu/DIAC.csv");
                    if ((iVar4 == 0) && (iVar4 = sens_list_update(), iVar4 != 0)) {
                      jiritsu_cpp_logrec(0x81,"DIAC list update error.");
                      goto LAB_0010b794;
                    }
                    if ((bVar2 & 2) == 0) goto LAB_0010b5a4;
                    iVar4 = sys_file_remove("/tmp/jiritsu.bak.tar");
                    iVar6 = sys_file_remove("/tmp/jiritsu.bak.hash");
                    if (iVar4 + iVar6 == 0) goto LAB_0010b5a4;
                    pcVar9 = "Recovery file remove error.";
                  }
                  else {
                    pcVar9 = "Jiritsu count file delete error.";
                  }
                  uVar5 = 0xb;
                  jiritsu_cpp_logrec(0x81,pcVar9);
                }
                else {
                  uVar5 = 5;
                  jiritsu_cpp_logrec(0x81,"RAM_DISK umount error.");
                }
              }
              else {
                uVar5 = 0x10;
                jiritsu_cpp_logrec(0x81,"Tar file extract error.");
              }
            }
            else {
              puVar8 = (uint *)__errno_location();
              jiritsu_cpp_logrec(0x81,"write err :errno=%d",*puVar8);
              jiritsu_cpp_logrec(0x81,"write err (ret = %d)",(uint)sVar7);
              ramdisk_umount("/tmp/jiritsu/ramdsk",1);
LAB_0010b794:
              uVar5 = 9;
            }
          }
        }
        else {
          uVar5 = 0x15;
          jiritsu_cpp_logrec(0x81,"DMM allocate error.");
        }
      }
      else {
        jiritsu_cpp_logrec(0x81,"Jiritsu partition mount error.");
LAB_0010b564:
        uVar5 = 4;
      }
    }
  }
  else {
    uVar5 = 0xf;
    jiritsu_cpp_logrec(0x81,"firm size over");
  }
  uVar5 = uVar5 | 0x10000000;
LAB_0010b5a4:
  *(uint *)(param_1 + 0x1c) = uVar5;
  if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(PTR___stack_chk_guard_0014af90,
                     local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
  }
  return uVar5;
}



--------------------------------------------------
FUNCTION: jiritsu_cpp_logrec @ 001072f8

/* jiritsu_cpp_logrec(unsigned char, char const*) */

void jiritsu_cpp_logrec(uchar param_1,char *param_2)

{
  undefined *puVar1;
  undefined8 local_38;
  char *local_30;
  undefined1 *local_28;
  undefined8 uStack_20;
  undefined1 auStack_18 [16];
  long local_8;
  
  puVar1 = PTR___stack_chk_guard_0014af90;
  local_38 = (ulong)CONCAT11(1,param_1);
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  local_28 = auStack_18;
  uStack_20 = 0;
  local_30 = param_2;
  jiritsu_logrec(&local_38,param_2,0);
  if (local_8 - *(long *)puVar1 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(local_8 - *(long *)puVar1,0);
  }
  return;
}



--------------------------------------------------
FUNCTION: ExecuteSenserCommand @ 00112d74

/* Jiritsu::CParserControl::ExecuteSenserCommand(OsalPacket*, DmmMgr*, unsigned int*) */

undefined8
Jiritsu::CParserControl::ExecuteSenserCommand(OsalPacket *param_1,DmmMgr *param_2,uint *param_3)

{
  long lVar1;
  undefined *puVar2;
  uint uVar3;
  long *plVar4;
  code *pcVar5;
  char *__s;
  size_t sVar6;
  ulong *puVar7;
  undefined8 local_88;
  char *local_80;
  char *local_78;
  ulong local_70;
  ulong local_68;
  ulong uStack_60;
  ulong local_58;
  ulong local_50;
  uint *local_48;
  int local_40;
  uint uStack_3c;
  ulong local_38;
  ulong uStack_30;
  ulong local_28;
  undefined8 local_20;
  uint *local_18;
  long local_10;
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  puVar7 = *(ulong **)(*(long *)param_2 + 8);
  local_38 = 0;
  uStack_30 = 0;
  local_28 = 0;
  local_20 = 0;
  local_68 = *puVar7;
  uStack_60 = puVar7[1];
  local_58 = puVar7[2];
  local_50 = (ulong)(uint)puVar7[3];
  _local_40 = CONCAT44(*(uint *)(param_2 + 0x10),*(int *)(param_1 + 0x20) + -0x1c);
  local_48 = (uint *)((long)puVar7 + 0x1c);
  local_10 = (ulong)*(uint *)(param_2 + 0x10) << 0x20;
  local_18 = local_48;
  if ((int)local_68 < 0) {
    if ((int)local_68 == -1) {
      uVar3 = DebugCommand((tag_ParserSensReqParam *)&local_68,(tag_ParserSensResParam *)&local_38);
    }
    else {
      uVar3 = 0xa0000005;
    }
  }
  else {
    plVar4 = (long *)getImInst();
    if ((plVar4 == (long *)0x0) || (*plVar4 == 0)) {
      uVar3 = 0x24;
    }
    else {
      lVar1 = plVar4[4];
      pcVar5 = (code *)dlsym(plVar4[3],"SenserCommandIf");
      __s = (char *)dlerror();
      if (__s == (char *)0x0) {
        uVar3 = (*pcVar5)(local_68 & 0xffffffff,(tag_ParserSensReqParam *)&local_68,&local_38,
                          *plVar4,lVar1);
        goto LAB_00112e8c;
      }
      sVar6 = strlen(__s);
      local_88 = 0x81;
      local_80 = "sym create err pErr";
      local_70 = sVar6 & 0xffffffff;
      local_78 = __s;
      jiritsu_logrec(&local_88);
      uVar3 = 0x102;
    }
    uVar3 = uVar3 | 0x10000000;
  }
LAB_00112e8c:
  *puVar7 = local_38;
  puVar7[1] = uStack_30;
  puVar7[2] = local_28;
  puVar2 = PTR___stack_chk_guard_0014af90;
  *(uint *)puVar7 = uVar3;
  *(uint *)(puVar7 + 3) = (uint)local_20;
  *param_3 = (int)local_10 + 0x1c;
  if (local_8 - *(long *)puVar2 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(local_8 - *(long *)puVar2,0);
  }
  return 0;
}



--------------------------------------------------
FUNCTION: jiritsu_cppdump_logrec @ 00107298

/* jiritsu_cppdump_logrec(unsigned char, char const*, unsigned char*, unsigned int) */

void jiritsu_cppdump_logrec(uchar param_1,char *param_2,uchar *param_3,uint param_4)

{
  undefined *puVar1;
  ulong local_28;
  char *local_20;
  uchar *local_18;
  ulong local_10;
  long local_8;
  
  puVar1 = PTR___stack_chk_guard_0014af90;
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  local_28 = (ulong)param_1;
  local_10 = (ulong)param_4;
  local_20 = param_2;
  local_18 = param_3;
  jiritsu_logrec(&local_28);
  if (local_8 - *(long *)puVar1 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(local_8 - *(long *)puVar1,0);
  }
  return;
}



--------------------------------------------------
FUNCTION: ~CImJiritsu @ 0010c724

/* IM_JIRITSU::CImJiritsu::~CImJiritsu() */

void __thiscall IM_JIRITSU::CImJiritsu::~CImJiritsu(CImJiritsu *this)

{
  *(undefined4 *)(this + 8) = 0;
  release(this);
  return;
}



--------------------------------------------------
FUNCTION: CFileAccess @ 001074a8

/* libJiritsu::CFileAccess::CFileAccess() */

void __thiscall libJiritsu::CFileAccess::CFileAccess(CFileAccess *this)

{
  *(undefined8 *)this = 0;
  *(undefined8 *)(this + 8) = 0xffffffffffffffff;
  *(undefined8 *)(this + 0x10) = 0;
  memset(this + 0x18,0,0x40e);
  memset(this + 0x426,0,0x40e);
  return;
}



--------------------------------------------------
FUNCTION: adj_cmd_compare_media @ 0010aea4

undefined8 adj_cmd_compare_media(long param_1)

{
  char cVar1;
  byte bVar2;
  uint uVar3;
  int iVar4;
  uint uVar5;
  char *pcVar6;
  tag_FILE_INFO atStack_1168 [2080];
  uint local_948;
  CFileAccess aCStack_940 [2104];
  undefined1 auStack_108 [256];
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  libJiritsu::CFileAccess::CFileAccess(aCStack_940);
  if (*(char *)(param_1 + 0x28) == '\x01') {
                    /* try { // try from 0010aef8 to 0010af33 has its CatchHandler @ 0010b118 */
    uVar3 = sys_media_mount(0);
    if (uVar3 != 0) goto LAB_0010af44;
    cVar1 = *(char *)(param_1 + 0x29);
    if (cVar1 == '\x01') {
      bVar2 = *(byte *)(param_1 + 0x2a);
                    /* try { // try from 0010af80 to 0010b0f3 has its CatchHandler @ 0010b118 */
      uVar5 = libJiritsu::CFileAccess::open(aCStack_940,"/mnt/compare",0x241);
      if ((int)uVar5 < 0) {
LAB_0010af8c:
        jiritsu_cpp_logrec(0x81,"adj_cmd_compare_media: open err ret = %d",uVar5);
        jiritsu_cppdump_logrec(0x84,"adj_cmd_compare_media: file",(uchar *)"/mnt/compare",0xc);
        uVar3 = 8;
      }
      else {
        uVar5 = libJiritsu::CFileAccess::write(aCStack_940,(void *)(param_1 + 0x2b),(ulong)bVar2);
        libJiritsu::CFileAccess::fsync(aCStack_940);
        libJiritsu::CFileAccess::close(aCStack_940);
        if (bVar2 == uVar5) goto LAB_0010af44;
        pcVar6 = "adj_cmd_compare_media: write err ret = %d";
LAB_0010aff8:
        jiritsu_cpp_logrec(0x81,pcVar6,uVar5);
        uVar3 = 9;
      }
    }
    else {
      if (cVar1 != '\x02') {
        if (cVar1 == '\0') {
          iVar4 = sys_file_chk_exist("/mnt/compare");
          if (iVar4 == 0) {
            iVar4 = sys_file_remove("/mnt/compare");
            uVar3 = 0;
            if (iVar4 != 0) {
              uVar3 = 0x1000000b;
            }
          }
          goto LAB_0010af44;
        }
        goto LAB_0010b110;
      }
      memset(auStack_108,0,0x100);
      iVar4 = libJiritsu::CFileAccess::stat("/mnt/compare",atStack_1168);
      if (iVar4 == 0) {
        if ((int)local_948 < 0x101) {
          uVar5 = libJiritsu::CFileAccess::open(aCStack_940,"/mnt/compare",0x101002);
          if ((int)uVar5 < 0) goto LAB_0010af8c;
          uVar5 = libJiritsu::CFileAccess::read(aCStack_940,auStack_108,(long)(int)local_948);
          libJiritsu::CFileAccess::fsync(aCStack_940);
          libJiritsu::CFileAccess::close(aCStack_940);
          if (local_948 != uVar5) {
            pcVar6 = "adj_cmd_compare_media: read err ret = %d";
            goto LAB_0010aff8;
          }
          uVar5 = memcmp(auStack_108,(void *)(param_1 + 0x2b),(ulong)*(byte *)(param_1 + 0x2a));
          if (uVar5 == 0) goto LAB_0010af44;
          jiritsu_cpp_logrec(0x81,"adj_cmd_compare_media: memcmp err ret = %d",uVar5);
          uVar3 = 0x13;
        }
        else {
          jiritsu_cpp_logrec(0x81,"adj_cmd_compare_media: read data size over size = %d",local_948);
          uVar3 = 0xf;
        }
      }
      else {
        jiritsu_cppdump_logrec(0x84,"adj_cmd_compare_media: file",(uchar *)"/mnt/compare",0xc);
        uVar3 = 6;
      }
    }
  }
  else {
LAB_0010b110:
    uVar3 = 0x201;
  }
  uVar3 = uVar3 | 0x10000000;
LAB_0010af44:
  *(uint *)(param_1 + 0x1c) = uVar3;
  libJiritsu::CFileAccess::close(aCStack_940);
  if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
  }
  return 0;
}



--------------------------------------------------
FUNCTION: packet_set_process_req_raw_data @ 00108f14

void packet_set_process_req_raw_data(undefined1 *param_1,undefined1 param_2,undefined4 param_3)

{
  long lVar1;
  
  param_1[1] = param_2;
  *(undefined4 *)(param_1 + 4) = 1;
  *param_1 = 2;
  lVar1 = DAT_0014bc50;
  *(undefined4 *)(param_1 + 8) = *(undefined4 *)(DAT_0014bc50 + 0xc);
  *(ulong *)(param_1 + 0x10) = (ulong)*(uint *)(lVar1 + 0x14);
  *(undefined4 *)(param_1 + 0x18) = param_3;
  return;
}



--------------------------------------------------
FUNCTION: CImJiritsu @ 0010c388

/* IM_JIRITSU::CImJiritsu::CImJiritsu() */

void __thiscall IM_JIRITSU::CImJiritsu::CImJiritsu(CImJiritsu *this)

{
  *(undefined8 *)this = 0;
  *(undefined8 *)(this + 8) = 0;
  *(undefined8 *)(this + 0x10) = 0;
  *(undefined8 *)(this + 0x18) = 0;
  *(undefined8 *)(this + 0x20) = 0;
  *(undefined8 *)(this + 0x28) = 0;
  *(undefined8 *)(this + 0x30) = 0;
  *(undefined8 *)(this + 0x38) = 0;
  *(undefined8 *)(this + 0x40) = 0;
  *(undefined8 *)(this + 0x48) = 0;
  *(undefined8 *)(this + 0x50) = 0;
  *(undefined8 *)(this + 0x58) = 0;
  *(undefined8 *)(this + 0x60) = 0;
  return;
}



--------------------------------------------------
FUNCTION: adj_cmd_get_file_list @ 0010911c

undefined8 adj_cmd_get_file_list(long param_1,DmmMgr *param_2,int *param_3)

{
  int iVar1;
  uint uVar2;
  uint *__s;
  int local_c;
  long local_8;
  
  local_c = 0;
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  __s = *(uint **)(*(long *)param_2 + 8);
  *(undefined4 *)(param_1 + 0x18) = 4;
  *param_3 = 4;
  if (*(char *)(param_1 + 0x28) == '\x01') {
    iVar1 = DmmMgr::dmm_alloc(param_2,0x304);
    if (iVar1 == 0) {
      __s = *(uint **)(*(long *)param_2 + 8);
      memset(__s,0,0xfa000);
      iVar1 = search_dir(&DAT_00113754,__s + 1,&local_c);
      if (-1 < iVar1) {
        uVar2 = 0;
        *param_3 = *param_3 + local_c;
        goto LAB_001091c8;
      }
      uVar2 = 0x14;
    }
    else {
      uVar2 = 0x15;
    }
  }
  else {
    uVar2 = 0x201;
  }
  uVar2 = uVar2 | 0x10000000;
LAB_001091c8:
  *__s = uVar2;
  if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(PTR___stack_chk_guard_0014af90,
                     local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
  }
  return 0;
}



--------------------------------------------------
FUNCTION: jiritsu_logrec @ 0010d6a4

void jiritsu_logrec(LOGREC_PARAM *param_1)

{
  JiritsuBlog *this;
  
  this = (JiritsuBlog *)JiritsuBlog::instance();
  JiritsuBlog::write(this,param_1);
  return;
}



--------------------------------------------------
FUNCTION: jiritsu_init @ 001074f0

void jiritsu_init(void)

{
  uint uVar1;
  int iVar2;
  CImJiritsu *this;
  char *pcVar3;
  undefined8 local_b0;
  undefined8 uStack_a8;
  undefined8 local_a0;
  undefined8 uStack_98;
  undefined8 local_90;
  undefined1 auStack_88 [128];
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  jiritsu_cpp_logrec(0x84,"jiritsu_init:");
  jiritsu_cpp_logrec(0x84,"begin");
  osal_reg_sync_msg_queue_cb(0x16f0480,PTR_g_cbHandle_0014afb8,&LAB_0010c01c,0);
  memset(&DAT_0014b850,0,0x400);
  local_b0 = 0;
  uStack_a8 = 0;
  local_a0 = 0;
  uStack_98 = 0;
  local_90 = 0;
  uVar1 = FUN_00107154(&local_b0);
  if (uVar1 == 0) {
    if (local_a0._4_4_ != 2) goto LAB_001075ec;
    iVar2 = FUN_00113148("/tmp/jmode",auStack_88);
    if (iVar2 == 0) {
      pcVar3 = "have jmode";
    }
    else {
      pcVar3 = "not jmode";
    }
  }
  else {
    jiritsu_cpp_logrec(0x81,"upm_get_boot_factor l_errUpm=",uVar1);
LAB_001075ec:
    if (DAT_0014bc58 != (CImJiritsu *)0x0) goto LAB_001075b0;
    this = operator_new(0x68);
                    /* try { // try from 00107608 to 0010760b has its CatchHandler @ 00107624 */
    IM_JIRITSU::CImJiritsu::CImJiritsu(this);
    DAT_0014bc58 = this;
    IM_JIRITSU::CImJiritsu::init(this);
    pcVar3 = "done";
  }
  jiritsu_cpp_logrec(0x84,pcVar3);
LAB_001075b0:
  if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(PTR___stack_chk_guard_0014af90,
                     local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
  }
  return;
}



--------------------------------------------------
FUNCTION: jiritsu_exit @ 00107648

void jiritsu_exit(void)

{
  CImJiritsu *pCVar1;
  
  osal_unreg_msg_queue_cb(0x16f0480,*(undefined8 *)PTR_g_cbHandle_0014afb8);
  if (DAT_0014bc58 != (CImJiritsu *)0x0) {
    IM_JIRITSU::CImJiritsu::exit(DAT_0014bc58);
    pCVar1 = DAT_0014bc58;
    if (DAT_0014bc58 != (CImJiritsu *)0x0) {
      IM_JIRITSU::CImJiritsu::~CImJiritsu(DAT_0014bc58);
      operator_delete(pCVar1);
    }
    DAT_0014bc58 = (CImJiritsu *)0x0;
  }
  return;
}



--------------------------------------------------
FUNCTION: jiritsu_sus @ 001076a4

void jiritsu_sus(void)

{
  jiritsu_cpp_logrec(0x84,"jiritsu_sus:");
  jiritsu_cpp_logrec(0x84,"begin");
  if (DAT_0014bc58 == (CImJiritsu *)0x0) {
    return;
  }
  IM_JIRITSU::CImJiritsu::sus(DAT_0014bc58);
  jiritsu_cpp_logrec(0x84,"done");
  return;
}



--------------------------------------------------
FUNCTION: jiritsu_res @ 001076f8

void jiritsu_res(void)

{
  uint uVar1;
  int iVar2;
  char *pcVar3;
  undefined8 local_b0;
  undefined8 uStack_a8;
  undefined8 local_a0;
  undefined8 uStack_98;
  undefined8 local_90;
  undefined1 auStack_88 [128];
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  jiritsu_cpp_logrec(0x84,"jiritsu_res");
  jiritsu_cpp_logrec(0x84,"begin");
  local_b0 = 0;
  uStack_a8 = 0;
  local_a0 = 0;
  uStack_98 = 0;
  local_90 = 0;
  uVar1 = FUN_00107154(&local_b0);
  if (uVar1 == 0) {
    if (local_a0._4_4_ != 2) goto LAB_001077bc;
    iVar2 = FUN_00113148("/tmp/jmode",auStack_88);
    if (iVar2 == 0) {
      pcVar3 = "have jmode";
    }
    else {
      pcVar3 = "not jmode";
    }
  }
  else {
    jiritsu_cpp_logrec(0x81,"upm_get_boot_factor err l_errUpm= ",uVar1);
LAB_001077bc:
    if (DAT_0014bc58 == (CImJiritsu *)0x0) goto LAB_00107780;
    IM_JIRITSU::CImJiritsu::res(DAT_0014bc58);
    pcVar3 = "done";
  }
  jiritsu_cpp_logrec(0x84,pcVar3);
LAB_00107780:
  if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(PTR___stack_chk_guard_0014af90,
                     local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
  }
  return;
}



--------------------------------------------------
FUNCTION: jiritsu_inact @ 001077e4

void jiritsu_inact(void)

{
  return;
}



--------------------------------------------------
FUNCTION: jiritsu_act @ 001077e8

void jiritsu_act(void)

{
  return;
}



--------------------------------------------------
FUNCTION: jiritsu_thread @ 001077ec

void jiritsu_thread(void *param_1)

{
  if (DAT_0014bc58 == (CImJiritsu *)0x0) {
    return;
  }
  IM_JIRITSU::CImJiritsu::jit_thread(DAT_0014bc58,param_1);
  return;
}



--------------------------------------------------
FUNCTION: ~FileAccessException @ 0010f534

/* libJiritsu::FileAccessException::~FileAccessException() */

void __thiscall libJiritsu::FileAccessException::~FileAccessException(FileAccessException *this)

{
  ~FileAccessException(this);
  operator_delete(this);
  return;
}



========== END OF REPORT ==========
