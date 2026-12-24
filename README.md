SONY A7V - JIRITSU REAL HANDLERS DEEP AUDIT
PROGRAM: libJiritsu.so
IMAGE BASE: 00100000
MAX CALL DEPTH: 2
================================================

SEED: cmd_mode
ADDRESS: 00108610

SEED: cmd_mount
ADDRESS: 0010adb8

SEED: cmd_format
ADDRESS: 00108860

SEED: cmd_start
ADDRESS: 00108b90

SEED: cmd_debug
ADDRESS: 00108e60

SEED: cmd_factory
ADDRESS: 00109400


##################################################
FUNCTION ANALYSIS
NAME: cmd_mode
ENTRY: 00108610
DEPTH: 0
THUNK: false
EXTERNAL: false
BODY: [[00108610, 0010885f]]
##################################################

--- DECOMPILED SOURCE ---

undefined8 cmd_mode(long param_1)

{
  byte bVar1;
  int iVar2;
  undefined *puVar3;
  uint uVar4;
  char local_188;
  char local_187;
  char local_186;
  undefined1 auStack_108 [256];
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  memset(&local_188,0,0x80);
  if (*(char *)(param_1 + 0x28) == '\0') {
    iVar2 = sys_file_chk_exist("/tmp/jmode");
    if (iVar2 != 0) {
LAB_00108760:
      uVar4 = 0;
      goto LAB_00108664;
    }
    iVar2 = mode_file_read("/tmp/jmode",&local_188,0x80);
    if (iVar2 == 0) {
      if (local_188 == 'J') {
        if (local_187 == 'J') {
          uVar4 = 1;
        }
        else {
          uVar4 = (uint)(local_187 == '1') << 1;
        }
      }
      else if (local_188 == ' ') {
        if (local_187 == ' ') {
          uVar4 = 3;
        }
        else {
          uVar4 = (uint)(local_187 == 'T') << 2;
        }
      }
      else {
        uVar4 = 0;
      }
      if (local_186 != 'E') {
        uVar4 = uVar4 | 0x80;
      }
      goto LAB_00108664;
    }
LAB_001086ac:
    uVar4 = 0xb;
  }
  else {
    if (*(char *)(param_1 + 0x28) == '\x01') {
      bVar1 = *(byte *)(param_1 + 0x29);
      switch(bVar1 & 0xf) {
      case 0:
        iVar2 = sys_file_remove("/tmp/jmode");
        if (iVar2 != 0) goto LAB_001086ac;
        goto LAB_00108760;
      case 1:
        uVar4 = 1;
        strcpy(&local_188,"JJ");
        break;
      case 2:
        uVar4 = 2;
        strcpy(&local_188,"J1");
        break;
      case 3:
        uVar4 = 3;
        strcpy(&local_188,"  ");
        break;
      case 4:
        uVar4 = 4;
        strcpy(&local_188," T");
        break;
      default:
        uVar4 = 0x10000201;
      }
      if (local_188 != '\0') {
        memset(auStack_108,0,0xff);
        if ((char)bVar1 < '\0') {
          uVar4 = uVar4 | 0x80;
          puVar3 = &DAT_00113475;
        }
        else {
          puVar3 = &DAT_00113479;
        }
        __snprintf_chk(auStack_108,0xff,1,0xff,puVar3,&local_188);
        iVar2 = mode_file_write("/tmp/jmode",auStack_108);
        if (iVar2 != 0) {
          uVar4 = 0x10000009;
        }
      }
      goto LAB_00108664;
    }
    uVar4 = 0x201;
  }
  uVar4 = uVar4 | 0x10000000;
LAB_00108664:
  puVar3 = PTR___stack_chk_guard_0014af90;
  *(uint *)(param_1 + 0x1c) = uVar4;
  if (local_8 - *(long *)puVar3 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(local_8 - *(long *)puVar3,0);
  }
  return 0;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014af90 | PTR___stack_chk_guard_0014af90 | ldr x0,[x21, #0xf90]
  FROM: 00108628
DATA/GLOBAL REF: 0014c0c8 | __stack_chk_guard | ldr x1,[x0]
  FROM: 00108638
CALL: cmd_mode [00108610] -> memset [00106460]
  SITE: 00108648
DATA/GLOBAL REF: 00108684 | LAB_00108684 | cbz w0,0x00108684
  FROM: 00108650
DATA/GLOBAL REF: 00108728 | LAB_00108728 | b.eq 0x00108728
  FROM: 00108658
DATA/GLOBAL REF: 0014af90 | PTR___stack_chk_guard_0014af90 | ldr x21,[x21, #0xf90]
  FROM: 00108664
DATA/GLOBAL REF: 0014c0c8 | __stack_chk_guard | ldr x1,[x21]
  FROM: 00108670
DATA/GLOBAL REF: 00108848 | LAB_00108848 | b.eq 0x00108848
  FROM: 0010867c
CALL: cmd_mode [00108610] -> __stack_chk_fail [00106260]
  SITE: 00108680
STRING REF: 00113197 | /tmp/jmode
  FROM: 0010868c
DATA/GLOBAL REF: 00113197 | s_/tmp/jmode_00113197 | mov x0,x19
  FROM: 0010868c
CALL: cmd_mode [00108610] -> sys_file_chk_exist [00106170]
  SITE: 00108690
DATA/GLOBAL REF: 00108760 | LAB_00108760 | cbnz w0,0x00108760
  FROM: 00108694
CALL: cmd_mode [00108610] -> mode_file_read [00106100]
  SITE: 001086a4
DATA/GLOBAL REF: 001086b4 | LAB_001086b4 | cbz w0,0x001086b4
  FROM: 001086a8
DATA/GLOBAL REF: 00108660 | LAB_00108660 | b 0x00108660
  FROM: 001086b0
DATA/GLOBAL REF: 001086ec | LAB_001086ec | b.ne 0x001086ec
  FROM: 001086bc
DATA/GLOBAL REF: 00108710 | LAB_00108710 | b.eq 0x00108710
  FROM: 001086c8
DATA/GLOBAL REF: 00108664 | LAB_00108664 | b.eq 0x00108664
  FROM: 001086e0
DATA/GLOBAL REF: 00108664 | LAB_00108664 | b 0x00108664
  FROM: 001086e8
DATA/GLOBAL REF: 00108718 | LAB_00108718 | b.ne 0x00108718
  FROM: 001086f0
DATA/GLOBAL REF: 00108720 | LAB_00108720 | b.eq 0x00108720
  FROM: 001086fc
DATA/GLOBAL REF: 001086d8 | LAB_001086d8 | b 0x001086d8
  FROM: 0010870c
DATA/GLOBAL REF: 0010883c | default | b.hi 0x0010883c
  FROM: 00108734
DATA/GLOBAL REF: 00113480 | switchdataD_00113480 | ldrb w0,[x0, w1, UXTW ]
  FROM: 00108740
DATA/GLOBAL REF: 00108750 | caseD_0 | br x0
  FROM: 0010874c
DATA/GLOBAL REF: 00108768 | caseD_1 | br x0
  FROM: 0010874c
DATA/GLOBAL REF: 001087e4 | caseD_2 | br x0
  FROM: 0010874c
DATA/GLOBAL REF: 001087fc | caseD_3 | br x0
  FROM: 0010874c
DATA/GLOBAL REF: 00108814 | caseD_4 | br x0
  FROM: 0010874c
DATA/GLOBAL REF: 00113197 | s_/tmp/jmode_00113197 | add x0,x0,#0x197
  FROM: 00108754
CALL: cmd_mode [00108610] -> sys_file_remove [00106900]
  SITE: 00108758
DATA/GLOBAL REF: 001086ac | LAB_001086ac | cbnz w0,0x001086ac
  FROM: 0010875c
DATA/GLOBAL REF: 00113469 | DAT_00113469 | add x1,x1,#0x469
  FROM: 00108774
CALL: cmd_mode [00108610] -> strcpy [00106650]
  SITE: 00108778
DATA/GLOBAL REF: 00108664 | LAB_00108664 | cbz w0,0x00108664
  FROM: 00108780
DATA/GLOBAL REF: 0010882c | LAB_0010882c | tbz w24,#0x7,0x0010882c
  FROM: 00108798
DATA/GLOBAL REF: 00113475 | DAT_00113475 | add x4,x4,#0x475
  FROM: 001087a8
CALL: cmd_mode [00108610] -> __snprintf_chk [00106530]
  SITE: 001087bc
CALL: cmd_mode [00108610] -> mode_file_write [001061b0]
  SITE: 001087cc
DATA/GLOBAL REF: 0011346c | DAT_0011346c | add x1,x1,#0x46c
  FROM: 001087f0
DATA/GLOBAL REF: 0010877c | LAB_0010877c | b 0x0010877c
  FROM: 001087f8
DATA/GLOBAL REF: 0011346f | DAT_0011346f | add x1,x1,#0x46f
  FROM: 00108808
DATA/GLOBAL REF: 00113472 | DAT_00113472 | add x1,x1,#0x472
  FROM: 00108820
DATA/GLOBAL REF: 00113479 | DAT_00113479 | add x4,x4,#0x479
  FROM: 00108834
DATA/GLOBAL REF: 001087ac | LAB_001087ac | b 0x001087ac
  FROM: 00108838


##################################################
FUNCTION ANALYSIS
NAME: cmd_mount
ENTRY: 0010adb8
DEPTH: 0
THUNK: false
EXTERNAL: false
BODY: [[0010adb8, 0010aea3]]
##################################################

--- DECOMPILED SOURCE ---

undefined8 cmd_mount(long param_1)

{
  char cVar1;
  int iVar2;
  uint uVar3;
  undefined8 uVar4;
  
  cVar1 = *(char *)(param_1 + 0x29);
  if (*(byte *)(param_1 + 0x28) == 0) {
    if (cVar1 == '\0') {
      iVar2 = sys_file_chk_exist(&DAT_00113485);
      if ((iVar2 == 0) || (iVar2 = sys_dir_create(&DAT_00113485), iVar2 == 0)) {
        iVar2 = sys_mount("/dev/nflasha6",&DAT_00113485);
        if (iVar2 == 0) {
LAB_0010ae34:
          uVar3 = 0;
          goto LAB_0010ae38;
        }
        uVar3 = 4;
      }
      else {
        uVar3 = 0xd;
      }
    }
    else if (cVar1 == '\x01') {
      iVar2 = libJiritsu::CFileAccess::sys_umount("/tmp/jiritsu");
      if (iVar2 == 0) {
        iVar2 = sys_file_remove(&DAT_00113485);
        if (iVar2 == 0) goto LAB_0010ae34;
        uVar3 = 0xe;
      }
      else {
        uVar3 = 5;
      }
    }
    else {
LAB_0010ade4:
      uVar3 = 0x201;
    }
    uVar3 = uVar3 | 0x10000000;
  }
  else {
    if (cVar1 == '\0') {
      uVar4 = 1;
    }
    else {
      if (cVar1 != '\x01') goto LAB_0010ade4;
      uVar4 = 0;
    }
    uVar3 = sys_media_mount(*(byte *)(param_1 + 0x28) - 1,uVar4);
  }
LAB_0010ae38:
  *(uint *)(param_1 + 0x1c) = uVar3;
  return 0;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0010ae78 | LAB_0010ae78 | cbnz w0,0x0010ae78
  FROM: 0010add4
DATA/GLOBAL REF: 0010adf0 | LAB_0010adf0 | cbz w1,0x0010adf0
  FROM: 0010add8
DATA/GLOBAL REF: 0010ae50 | LAB_0010ae50 | b.eq 0x0010ae50
  FROM: 0010ade0
DATA/GLOBAL REF: 0010ae38 | LAB_0010ae38 | b 0x0010ae38
  FROM: 0010adec
DATA/GLOBAL REF: 00113485 | DAT_00113485 | mov x0,x21
  FROM: 0010adf8
CALL: cmd_mount [0010adb8] -> sys_file_chk_exist [00106170]
  SITE: 0010adfc
DATA/GLOBAL REF: 0010ae20 | LAB_0010ae20 | cbnz w0,0x0010ae20
  FROM: 0010ae00
DATA/GLOBAL REF: 00113485 | DAT_00113485 | add x1,x20,#0x485
  FROM: 0010ae08
STRING REF: 001134af | /dev/nflasha6
  FROM: 0010ae0c
DATA/GLOBAL REF: 001134af | s_/dev/nflasha6_001134af | add x0,x0,#0x4af
  FROM: 0010ae0c
CALL: cmd_mount [0010adb8] -> sys_mount [00106130]
  SITE: 0010ae10
DATA/GLOBAL REF: 0010ae34 | LAB_0010ae34 | cbz w0,0x0010ae34
  FROM: 0010ae14
DATA/GLOBAL REF: 0010ade8 | LAB_0010ade8 | b 0x0010ade8
  FROM: 0010ae1c
CALL: cmd_mount [0010adb8] -> sys_dir_create [00106700]
  SITE: 0010ae24
DATA/GLOBAL REF: 0010ae04 | LAB_0010ae04 | cbz w0,0x0010ae04
  FROM: 0010ae28
DATA/GLOBAL REF: 00113485 | DAT_00113485 | mov x0,x20
  FROM: 0010ae58
CALL: cmd_mount [0010adb8] -> sys_umount [00107000]
  SITE: 0010ae5c
DATA/GLOBAL REF: 0010ae9c | LAB_0010ae9c | cbnz w0,0x0010ae9c
  FROM: 0010ae60
CALL: cmd_mount [0010adb8] -> sys_file_remove [00106900]
  SITE: 0010ae68
DATA/GLOBAL REF: 0010ae8c | LAB_0010ae8c | cbz w1,0x0010ae8c
  FROM: 0010ae78
DATA/GLOBAL REF: 0010ade4 | LAB_0010ade4 | b.ne 0x0010ade4
  FROM: 0010ae80
DATA/GLOBAL REF: 0010ae90 | LAB_0010ae90 | b 0x0010ae90
  FROM: 0010ae88
CALL: cmd_mount [0010adb8] -> sys_media_mount [00106370]
  SITE: 0010ae94


##################################################
FUNCTION ANALYSIS
NAME: cmd_format
ENTRY: 00108860
DEPTH: 0
THUNK: false
EXTERNAL: false
BODY: [[00108860, 00108b8f]]
##################################################

--- DECOMPILED SOURCE ---

undefined8 cmd_format(long param_1)

{
  undefined *puVar1;
  uint uVar2;
  int iVar3;
  int iVar4;
  DIR *__dirp;
  dirent *pdVar5;
  size_t sVar6;
  uint *puVar7;
  char *pcVar8;
  uint uVar9;
  long local_108 [16];
  long local_88 [16];
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  if (*(char *)(param_1 + 0x28) == '\0') {
    iVar3 = FUN_00113148(&DAT_00113485,local_108);
    if ((iVar3 != 0) || (iVar3 = FUN_00113148(&DAT_001134aa,local_88), iVar3 != 0)) {
      jiritsu_cpp_logrec(0x81,"cmd_format: folder name");
      goto LAB_001088d0;
    }
    if ((local_108[0] == local_88[0]) &&
       (iVar3 = sys_mount("/dev/nflasha6",&DAT_00113485), iVar3 != 0)) {
LAB_00108968:
      uVar9 = 4;
    }
    else if ((DAT_0014bc58 == (CImJiritsu *)0x0) ||
            (iVar3 = IM_JIRITSU::CImJiritsu::stop(DAT_0014bc58), iVar3 == 10)) {
      uVar2 = sys_rm_tree("/tmp/jiritsu");
      if (uVar2 == 0) {
        iVar3 = unlink("/tmp/jbusy");
        if (iVar3 != 0) {
          puVar7 = (uint *)__errno_location();
          uVar2 = *puVar7;
          if (uVar2 != 2) {
            uVar9 = uVar2 | 0x20000000;
            pcVar8 = "cmd_format: delete jbusy=%d";
            goto LAB_0010892c;
          }
        }
        iVar3 = unlink("/tmp/jmode");
        if (iVar3 != 0) {
          puVar7 = (uint *)__errno_location();
          uVar2 = *puVar7;
          if (uVar2 != 2) {
            uVar9 = uVar2 | 0x20000000;
            pcVar8 = "[cmd_format] delete jbusy error. (%d)";
            goto LAB_0010892c;
          }
        }
LAB_00108b68:
        uVar9 = 0;
        goto LAB_00108934;
      }
      if (uVar2 != 0xffffffff) {
        uVar9 = uVar2 | 0x20000000;
        pcVar8 = "cmd_format: sys_rm_tree err=%d";
LAB_0010892c:
        jiritsu_cpp_logrec(0x81,pcVar8,uVar2);
        goto LAB_00108934;
      }
      uVar9 = 0x1c;
    }
    else {
      uVar9 = 0x11;
      jiritsu_cpp_logrec(0x81,"cmd_format: thread stop");
    }
  }
  else if (*(char *)(param_1 + 0x28) == '\x10') {
    iVar3 = open("/tmp/jiritsu",0x4000);
    if (-1 < iVar3) {
      iVar4 = FUN_00113148(&DAT_00113485,local_108);
      if ((iVar4 == 0) && (iVar4 = FUN_00113148(&DAT_001134aa,local_88), iVar4 == 0)) {
        if ((local_108[0] == local_88[0]) &&
           (iVar4 = sys_mount("/dev/nflasha6",&DAT_00113485), iVar4 != 0)) {
          close(iVar3);
          goto LAB_00108968;
        }
        __dirp = fdopendir(iVar3);
        if (__dirp == (DIR *)0x0) {
          jiritsu_cpp_logrec(0x81,"cmd_format: opendir");
          uVar9 = 0x1b;
          close(iVar3);
        }
        else {
          do {
            pdVar5 = readdir(__dirp);
            if (pdVar5 == (dirent *)0x0) {
              closedir(__dirp);
              iVar3 = open("/tmp/jbusy",0);
              if (iVar3 < 0) {
                puVar7 = (uint *)__errno_location();
                jiritsu_cpp_logrec(0x81,"[ERROR] JBUSY exists check error. (errno=%d)",*puVar7);
                goto LAB_00108b24;
              }
              close(iVar3);
              goto LAB_00108b68;
            }
            pcVar8 = pdVar5->d_name;
          } while ((pdVar5->d_name[0] == '.') &&
                  ((sVar6 = strlen(pcVar8), sVar6 == 1 || (pdVar5->d_name[1] == '.'))));
          jiritsu_cpp_logrec(0x81,"cmd_format: exist");
          sVar6 = strlen(pcVar8);
          jiritsu_cppdump_logrec(0x81,"cmd_format: exist: %s",(uchar *)pcVar8,(uint)sVar6);
          closedir(__dirp);
LAB_00108b24:
          uVar9 = 0x1a;
        }
        goto LAB_001088a0;
      }
      jiritsu_cpp_logrec(0x81,"cmd_format: folder name");
      close(iVar3);
    }
LAB_001088d0:
    uVar9 = 7;
  }
  else {
    uVar9 = 0x201;
  }
LAB_001088a0:
  uVar9 = uVar9 | 0x10000000;
LAB_00108934:
  puVar1 = PTR___stack_chk_guard_0014af90;
  *(uint *)(param_1 + 0x1c) = uVar9;
  if (local_8 - *(long *)puVar1 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(local_8 - *(long *)puVar1,0);
  }
  return 0;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014af90 | PTR___stack_chk_guard_0014af90 | ldr x0,[x20, #0xf90]
  FROM: 00108878
DATA/GLOBAL REF: 001088a8 | LAB_001088a8 | cbz w0,0x001088a8
  FROM: 00108890
DATA/GLOBAL REF: 001089f4 | LAB_001089f4 | b.eq 0x001089f4
  FROM: 00108898
DATA/GLOBAL REF: 00108934 | LAB_00108934 | b 0x00108934
  FROM: 001088a4
DATA/GLOBAL REF: 00113485 | DAT_00113485 | mov x0,x19
  FROM: 001088b4
CALL: cmd_format [00108860] -> FUN_00113148 [00113148]
  SITE: 001088b8
DATA/GLOBAL REF: 001088d8 | LAB_001088d8 | cbz w0,0x001088d8
  FROM: 001088bc
STRING REF: 00113492 | cmd_format: folder name
  FROM: 001088c8
DATA/GLOBAL REF: 00113492 | s_cmd_format:_folder_name_00113492 | add x1,x1,#0x492
  FROM: 001088c8
CALL: cmd_format [00108860] -> jiritsu_cpp_logrec [00106750]
  SITE: 001088cc
DATA/GLOBAL REF: 001088a0 | LAB_001088a0 | b 0x001088a0
  FROM: 001088d4
DATA/GLOBAL REF: 001134aa | DAT_001134aa | add x0,x0,#0x4aa
  FROM: 001088e0
DATA/GLOBAL REF: 001088c0 | LAB_001088c0 | cbnz w0,0x001088c0
  FROM: 001088e8
DATA/GLOBAL REF: 00108954 | LAB_00108954 | b.eq 0x00108954
  FROM: 001088f8
DATA/GLOBAL REF: 0014bc58 | DAT_0014bc58 | ldr x0,[x0, #0xc58]
  FROM: 00108900
DATA/GLOBAL REF: 00108970 | LAB_00108970 | cbnz x0,0x00108970
  FROM: 00108904
DATA/GLOBAL REF: 00113485 | DAT_00113485 | add x0,x21,#0x485
  FROM: 00108908
CALL: cmd_format [00108860] -> sys_rm_tree [00106710]
  SITE: 0010890c
DATA/GLOBAL REF: 00108994 | LAB_00108994 | cbz w0,0x00108994
  FROM: 00108914
DATA/GLOBAL REF: 00108b70 | LAB_00108b70 | b.eq 0x00108b70
  FROM: 0010891c
STRING REF: 001134d5 | cmd_format: sys_rm_tree err=%d
  FROM: 00108928
DATA/GLOBAL REF: 001134d5 | s_cmd_format:_sys_rm_tree_err=%d_001134d5 | add x1,x1,#0x4d5
  FROM: 00108928
CALL: cmd_format [00108860] -> jiritsu_cpp_logrec [00106150]
  SITE: 00108930
DATA/GLOBAL REF: 0014af90 | PTR___stack_chk_guard_0014af90 | ldr x20,[x20, #0xf90]
  FROM: 00108934
DATA/GLOBAL REF: 0014c0c8 | __stack_chk_guard | ldr x1,[x20]
  FROM: 00108940
DATA/GLOBAL REF: 00108b78 | LAB_00108b78 | b.eq 0x00108b78
  FROM: 0010894c
CALL: cmd_format [00108860] -> __stack_chk_fail [00106260]
  SITE: 00108950
DATA/GLOBAL REF: 00113485 | DAT_00113485 | mov x1,x19
  FROM: 00108958
CALL: cmd_format [00108860] -> sys_mount [00106130]
  SITE: 00108960
DATA/GLOBAL REF: 001088fc | LAB_001088fc | cbz w0,0x001088fc
  FROM: 00108964
CALL: cmd_format [00108860] -> stop [00106560]
  SITE: 00108970
DATA/GLOBAL REF: 00108908 | LAB_00108908 | b.eq 0x00108908
  FROM: 00108978
STRING REF: 001134bd | cmd_format: thread stop
  FROM: 00108984
DATA/GLOBAL REF: 001134bd | s_cmd_format:_thread_stop_001134bd | add x1,x1,#0x4bd
  FROM: 00108984
STRING REF: 001134f4 | /tmp/jbusy
  FROM: 00108998
DATA/GLOBAL REF: 001134f4 | s_/tmp/jbusy_001134f4 | add x0,x0,#0x4f4
  FROM: 00108998
CALL: cmd_format [00108860] -> unlink [00106780]
  SITE: 0010899c
DATA/GLOBAL REF: 001089c4 | LAB_001089c4 | cbz w0,0x001089c4
  FROM: 001089a0
CALL: cmd_format [00108860] -> __errno_location [00106bb0]
  SITE: 001089a4
DATA/GLOBAL REF: 001089c4 | LAB_001089c4 | b.eq 0x001089c4
  FROM: 001089b0
STRING REF: 001134ff | cmd_format: delete jbusy=%d
  FROM: 001089bc
DATA/GLOBAL REF: 001134ff | s_cmd_format:_delete_jbusy=%d_001134ff | add x1,x1,#0x4ff
  FROM: 001089bc
DATA/GLOBAL REF: 0010892c | LAB_0010892c | b 0x0010892c
  FROM: 001089c0
DATA/GLOBAL REF: 00108b68 | LAB_00108b68 | cbz w0,0x00108b68
  FROM: 001089d0
DATA/GLOBAL REF: 00108b68 | LAB_00108b68 | b.eq 0x00108b68
  FROM: 001089e0
STRING REF: 0011351b | [cmd_format] delete jbusy error. (%d)
  FROM: 001089ec
DATA/GLOBAL REF: 0011351b | s_[cmd_format]_delete_jbusy_error._0011351b | add x1,x1,#0x51b
  FROM: 001089ec
CALL: cmd_format [00108860] -> open [001062e0]
  SITE: 00108a04
DATA/GLOBAL REF: 001088d0 | LAB_001088d0 | tbnz w0,#0x1f,0x001088d0
  FROM: 00108a0c
DATA/GLOBAL REF: 00108a64 | LAB_00108a64 | cbnz w0,0x00108a64
  FROM: 00108a1c
DATA/GLOBAL REF: 00108a80 | LAB_00108a80 | b.ne 0x00108a80
  FROM: 00108a40
DATA/GLOBAL REF: 00113485 | DAT_00113485 | mov x1,x21
  FROM: 00108a48
DATA/GLOBAL REF: 00108a80 | LAB_00108a80 | cbz w0,0x00108a80
  FROM: 00108a54
CALL: cmd_format [00108860] -> close [00106ca0]
  SITE: 00108a5c
DATA/GLOBAL REF: 00108968 | LAB_00108968 | b 0x00108968
  FROM: 00108a60
DATA/GLOBAL REF: 001088d0 | LAB_001088d0 | b 0x001088d0
  FROM: 00108a7c
CALL: cmd_format [00108860] -> fdopendir [00106940]
  SITE: 00108a84
DATA/GLOBAL REF: 00108ab0 | LAB_00108ab0 | cbnz x0,0x00108ab0
  FROM: 00108a8c
STRING REF: 00113541 | cmd_format: opendir
  FROM: 00108a94
DATA/GLOBAL REF: 00113541 | s_cmd_format:_opendir_00113541 | add x1,x1,#0x541
  FROM: 00108a94
CALL: cmd_format [00108860] -> readdir [001068e0]
  SITE: 00108ab4
DATA/GLOBAL REF: 00108b2c | LAB_00108b2c | cbz x0,0x00108b2c
  FROM: 00108abc
DATA/GLOBAL REF: 00108aec | LAB_00108aec | b.ne 0x00108aec
  FROM: 00108acc
CALL: cmd_format [00108860] -> strlen [00106220]
  SITE: 00108ad4
DATA/GLOBAL REF: 00108ab0 | LAB_00108ab0 | b.eq 0x00108ab0
  FROM: 00108adc
STRING REF: 00113555 | cmd_format: exist
  FROM: 00108af0
DATA/GLOBAL REF: 00113555 | s_cmd_format:_exist_00113555 | add x1,x1,#0x555
  FROM: 00108af0
STRING REF: 00113567 | cmd_format: exist: %s
  FROM: 00108b10
DATA/GLOBAL REF: 00113567 | s_cmd_format:_exist:_%s_00113567 | add x1,x1,#0x567
  FROM: 00108b10
CALL: cmd_format [00108860] -> jiritsu_cppdump_logrec [00106a20]
  SITE: 00108b18
CALL: cmd_format [00108860] -> closedir [001066c0]
  SITE: 00108b20
DATA/GLOBAL REF: 00108b64 | LAB_00108b64 | tbz w0,#0x1f,0x00108b64
  FROM: 00108b44
STRING REF: 0011357d | [ERROR] JBUSY exists check error. (errno=%d)
  FROM: 00108b58
DATA/GLOBAL REF: 0011357d | s_[ERROR]_JBUSY_exists_check_error_0011357d | add x1,x1,#0x57d
  FROM: 00108b58
DATA/GLOBAL REF: 00108b24 | LAB_00108b24 | b 0x00108b24
  FROM: 00108b60


##################################################
FUNCTION ANALYSIS
NAME: cmd_start
ENTRY: 00108b90
DEPTH: 0
THUNK: false
EXTERNAL: false
BODY: [[00108b90, 00108e5f]]
##################################################

--- DECOMPILED SOURCE ---

undefined8 cmd_start(long param_1)

{
  undefined *puVar1;
  uchar uVar2;
  int iVar3;
  uint uVar4;
  char *pcVar5;
  undefined4 local_14;
  char local_10;
  char local_f;
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  if (*(char *)(param_1 + 0x28) == '\x01') {
    iVar3 = mode_file_read("/tmp/jmode",&local_10,2);
    if (iVar3 == 0) {
      if ((local_10 == ' ') || (local_f == ' ')) goto LAB_00108c38;
      pcVar5 = "cmd_start: jmode err not Manual";
      uVar2 = 0x81;
LAB_00108c04:
      jiritsu_cpp_logrec(uVar2,pcVar5);
      uVar4 = 0x12;
    }
    else {
      uVar4 = 6;
    }
  }
  else {
LAB_00108c38:
    if (DAT_0014bc58 == (CImJiritsu *)0x0) {
      jiritsu_cpp_logrec(0x81,"cmd_start: g_pImJInst is NULL");
      uVar4 = 0x18;
    }
    else if (*(int *)(DAT_0014bc58 + 8) == 10) {
      IM_JIRITSU::CImJiritsu::init(DAT_0014bc58);
      iVar3 = 10;
      do {
        if (*(int *)(DAT_0014bc58 + 8) == 0xe) goto LAB_00108cac;
        usleep(100000);
        iVar3 = iVar3 + -1;
      } while (iVar3 != 0);
      jiritsu_cpp_logrec(0x81,"cmd_start: Thred create fail");
      uVar4 = 0x19;
    }
    else {
LAB_00108cac:
      if (*(char *)(param_1 + 0x28) == '\0') {
        local_14 = *(undefined4 *)(DAT_0014bc58 + 8);
        switch(local_14) {
        case 2:
        case 9:
        case 0xe:
          uVar4 = 0x100;
          break;
        default:
          jiritsu_cppdump_logrec(0x84,"cmd_start: status ",(uchar *)&local_14,1);
          uVar4 = 0x202;
          break;
        case 0xb:
          jiritsu_cpp_logrec(0x84,"cmd_start: DIR_MOUNT_FAIL");
          uVar4 = 4;
          break;
        case 0xc:
          jiritsu_cpp_logrec(0x84,"cmd_start: DIR_NOTHING");
          uVar4 = 7;
          break;
        case 0xf:
          uVar2 = 0x84;
          pcVar5 = "cmd_start: JMODE_OPEN_FAIL";
          goto LAB_00108c04;
        case 0x10:
          jiritsu_cpp_logrec(0x84,"cmd_start: SCR_CREATE_FAIL");
          uVar4 = 0x104;
          break;
        case 0x11:
          jiritsu_cpp_logrec(0x84,"cmd_start: SCR_LOAD_FAIL");
          uVar4 = 0x105;
          break;
        case 0x12:
          jiritsu_cpp_logrec(0x84,"cmd_start: SO_OPEN_FAIL");
          uVar4 = 0x101;
          break;
        case 0x13:
          jiritsu_cpp_logrec(0x84,"cmd_start: SYM_LOAD_FAIL");
          uVar4 = 0x102;
          break;
        case 0x14:
          jiritsu_cpp_logrec(0x84,"cmd_start: SYM_SCR_FAIL");
          uVar4 = 0x103;
          break;
        case 0x18:
          jiritsu_cpp_logrec(0x84,"cmd_start: RUN_FAIL");
          uVar4 = 0x106;
          break;
        case 0x19:
          jiritsu_cpp_logrec(0x84,"cmd_start: RUN_START");
          uVar4 = 0x107;
          break;
        case 0x1a:
          jiritsu_cpp_logrec(0x84,"cmd_start: RUN_BUSY");
          uVar4 = 0x108;
          break;
        case 0x1c:
          jiritsu_cpp_logrec(0x84,"cmd_start: SYM_RUN_FAIL");
          uVar4 = 0x109;
          break;
        case 0x1d:
          goto switchD_00108cf0_caseD_1d;
        }
      }
      else {
        if (*(char *)(param_1 + 0x28) == '\x01') {
          IM_JIRITSU::CImJiritsu::run(DAT_0014bc58,(char *)0x0);
switchD_00108cf0_caseD_1d:
          uVar4 = 0;
          goto LAB_00108c18;
        }
        uVar4 = 0x201;
      }
    }
  }
  uVar4 = uVar4 | 0x10000000;
LAB_00108c18:
  puVar1 = PTR___stack_chk_guard_0014af90;
  *(uint *)(param_1 + 0x1c) = uVar4;
  if (local_8 - *(long *)puVar1 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(local_8 - *(long *)puVar1,0);
  }
  return 0;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014af90 | PTR___stack_chk_guard_0014af90 | ldr x0,[x19, #0xf90]
  FROM: 00108ba8
DATA/GLOBAL REF: 00108c38 | LAB_00108c38 | b.ne 0x00108c38
  FROM: 00108bc4
CALL: cmd_start [00108b90] -> mode_file_read [00106100]
  SITE: 00108bd8
DATA/GLOBAL REF: 00108c10 | LAB_00108c10 | cbnz w0,0x00108c10
  FROM: 00108bdc
DATA/GLOBAL REF: 00108c38 | LAB_00108c38 | b.eq 0x00108c38
  FROM: 00108be8
STRING REF: 001135aa | cmd_start: jmode err not Manual
  FROM: 00108bfc
DATA/GLOBAL REF: 001135aa | s_cmd_start:_jmode_err_not_Manual_001135aa | add x1,x1,#0x5aa
  FROM: 00108bfc
CALL: cmd_start [00108b90] -> jiritsu_cpp_logrec [00106750]
  SITE: 00108c04
DATA/GLOBAL REF: 00108c14 | LAB_00108c14 | b 0x00108c14
  FROM: 00108c0c
DATA/GLOBAL REF: 0014af90 | PTR___stack_chk_guard_0014af90 | ldr x19,[x19, #0xf90]
  FROM: 00108c18
DATA/GLOBAL REF: 0014c0c8 | __stack_chk_guard | ldr x1,[x19]
  FROM: 00108c24
DATA/GLOBAL REF: 00108e48 | LAB_00108e48 | b.eq 0x00108e48
  FROM: 00108c30
CALL: cmd_start [00108b90] -> __stack_chk_fail [00106260]
  SITE: 00108c34
DATA/GLOBAL REF: 0014bc58 | DAT_0014bc58 | ldr x0,[x20, #0xc58]
  FROM: 00108c3c
DATA/GLOBAL REF: 00108c5c | LAB_00108c5c | cbnz x0,0x00108c5c
  FROM: 00108c40
STRING REF: 001135ca | cmd_start: g_pImJInst is NULL
  FROM: 00108c4c
DATA/GLOBAL REF: 001135ca | s_cmd_start:_g_pImJInst_is_NULL_001135ca | add x1,x1,#0x5ca
  FROM: 00108c4c
DATA/GLOBAL REF: 00108cac | LAB_00108cac | b.ne 0x00108cac
  FROM: 00108c64
CALL: cmd_start [00108b90] -> init [00106d30]
  SITE: 00108c6c
DATA/GLOBAL REF: 00108cac | LAB_00108cac | b.eq 0x00108cac
  FROM: 00108c80
CALL: cmd_start [00108b90] -> usleep [00106b40]
  SITE: 00108c88
DATA/GLOBAL REF: 00108c74 | LAB_00108c74 | b.ne 0x00108c74
  FROM: 00108c90
STRING REF: 00113719 | cmd_start: Thred create fail
  FROM: 00108c9c
DATA/GLOBAL REF: 00113719 | s_cmd_start:_Thred_create_fail_00113719 | add x1,x1,#0x719
  FROM: 00108c9c
DATA/GLOBAL REF: 00108cc4 | LAB_00108cc4 | cbz w0,0x00108cc4
  FROM: 00108cb0
DATA/GLOBAL REF: 00108e34 | LAB_00108e34 | b.eq 0x00108e34
  FROM: 00108cb8
DATA/GLOBAL REF: 00108e14 | caseD_3 | b.hi 0x00108e14
  FROM: 00108cd8
DATA/GLOBAL REF: 00113738 | switchdataD_00113738 | ldrb w0,[x1, w0, UXTW ]
  FROM: 00108ce4
DATA/GLOBAL REF: 00108cf4 | caseD_2 | br x0
  FROM: 00108cf0
DATA/GLOBAL REF: 00108e14 | caseD_3 | br x0
  FROM: 00108cf0
DATA/GLOBAL REF: 00108cfc | caseD_b | br x0
  FROM: 00108cf0
DATA/GLOBAL REF: 00108d14 | caseD_c | br x0
  FROM: 00108cf0
DATA/GLOBAL REF: 00108d2c | caseD_f | br x0
  FROM: 00108cf0
DATA/GLOBAL REF: 00108d3c | caseD_10 | br x0
  FROM: 00108cf0
DATA/GLOBAL REF: 00108d54 | caseD_11 | br x0
  FROM: 00108cf0
DATA/GLOBAL REF: 00108d6c | caseD_12 | br x0
  FROM: 00108cf0
DATA/GLOBAL REF: 00108d84 | caseD_13 | br x0
  FROM: 00108cf0
DATA/GLOBAL REF: 00108d9c | caseD_14 | br x0
  FROM: 00108cf0
DATA/GLOBAL REF: 00108db4 | caseD_18 | br x0
  FROM: 00108cf0
DATA/GLOBAL REF: 00108dcc | caseD_19 | br x0
  FROM: 00108cf0
DATA/GLOBAL REF: 00108de4 | caseD_1a | br x0
  FROM: 00108cf0
DATA/GLOBAL REF: 00108dfc | caseD_1c | br x0
  FROM: 00108cf0
DATA/GLOBAL REF: 00108e40 | caseD_1d | br x0
  FROM: 00108cf0
STRING REF: 001135e8 | cmd_start: DIR_MOUNT_FAIL
  FROM: 00108d04
DATA/GLOBAL REF: 001135e8 | s_cmd_start:_DIR_MOUNT_FAIL_001135e8 | add x1,x1,#0x5e8
  FROM: 00108d04
STRING REF: 00113602 | cmd_start: DIR_NOTHING
  FROM: 00108d1c
DATA/GLOBAL REF: 00113602 | s_cmd_start:_DIR_NOTHING_00113602 | add x1,x1,#0x602
  FROM: 00108d1c
STRING REF: 00113619 | cmd_start: JMODE_OPEN_FAIL
  FROM: 00108d34
DATA/GLOBAL REF: 00113619 | s_cmd_start:_JMODE_OPEN_FAIL_00113619 | add x1,x1,#0x619
  FROM: 00108d34
DATA/GLOBAL REF: 00108c04 | LAB_00108c04 | b 0x00108c04
  FROM: 00108d38
STRING REF: 00113634 | cmd_start: SCR_CREATE_FAIL
  FROM: 00108d44
DATA/GLOBAL REF: 00113634 | s_cmd_start:_SCR_CREATE_FAIL_00113634 | add x1,x1,#0x634
  FROM: 00108d44
STRING REF: 0011364f | cmd_start: SCR_LOAD_FAIL
  FROM: 00108d5c
DATA/GLOBAL REF: 0011364f | s_cmd_start:_SCR_LOAD_FAIL_0011364f | add x1,x1,#0x64f
  FROM: 00108d5c
STRING REF: 00113668 | cmd_start: SO_OPEN_FAIL
  FROM: 00108d74
DATA/GLOBAL REF: 00113668 | s_cmd_start:_SO_OPEN_FAIL_00113668 | add x1,x1,#0x668
  FROM: 00108d74
STRING REF: 00113680 | cmd_start: SYM_LOAD_FAIL
  FROM: 00108d8c
DATA/GLOBAL REF: 00113680 | s_cmd_start:_SYM_LOAD_FAIL_00113680 | add x1,x1,#0x680
  FROM: 00108d8c
STRING REF: 00113699 | cmd_start: SYM_SCR_FAIL
  FROM: 00108da4
DATA/GLOBAL REF: 00113699 | s_cmd_start:_SYM_SCR_FAIL_00113699 | add x1,x1,#0x699
  FROM: 00108da4
STRING REF: 001136b1 | cmd_start: RUN_FAIL
  FROM: 00108dbc
DATA/GLOBAL REF: 001136b1 | s_cmd_start:_RUN_FAIL_001136b1 | add x1,x1,#0x6b1
  FROM: 00108dbc
STRING REF: 001136c5 | cmd_start: RUN_START
  FROM: 00108dd4
DATA/GLOBAL REF: 001136c5 | s_cmd_start:_RUN_START_001136c5 | add x1,x1,#0x6c5
  FROM: 00108dd4
STRING REF: 001136da | cmd_start: RUN_BUSY
  FROM: 00108dec
DATA/GLOBAL REF: 001136da | s_cmd_start:_RUN_BUSY_001136da | add x1,x1,#0x6da
  FROM: 00108dec
STRING REF: 001136ee | cmd_start: SYM_RUN_FAIL
  FROM: 00108e04
DATA/GLOBAL REF: 001136ee | s_cmd_start:_SYM_RUN_FAIL_001136ee | add x1,x1,#0x6ee
  FROM: 00108e04
STRING REF: 00113706 | cmd_start: status 
  FROM: 00108e24
DATA/GLOBAL REF: 00113706 | s_cmd_start:_status_00113706 | add x1,x1,#0x706
  FROM: 00108e24
CALL: cmd_start [00108b90] -> jiritsu_cppdump_logrec [00106a20]
  SITE: 00108e28
CALL: cmd_start [00108b90] -> run [00106660]
  SITE: 00108e3c
DATA/GLOBAL REF: 00108c18 | LAB_00108c18 | b 0x00108c18
  FROM: 00108e44


##################################################
FUNCTION ANALYSIS
NAME: cmd_debug
ENTRY: 00108e60
DEPTH: 0
THUNK: false
EXTERNAL: false
BODY: [[00108e60, 00108e9f]]
##################################################

--- DECOMPILED SOURCE ---

undefined8 cmd_debug(long param_1)

{
  undefined4 uVar1;
  
  uVar1 = sys_set_timeofday(0x7e1,7,4,0x15,0x2a,0x1a);
  *(undefined4 *)(param_1 + 0x1c) = uVar1;
  return 0;
}



--- INSTRUCTIONS / REFERENCES ---
CALL: cmd_debug [00108e60] -> sys_set_timeofday [00106820]
  SITE: 00108e88


##################################################
FUNCTION ANALYSIS
NAME: cmd_factory
ENTRY: 00109400
DEPTH: 0
THUNK: false
EXTERNAL: false
BODY: [[00109400, 0010956f]]
##################################################

--- DECOMPILED SOURCE ---

uint cmd_factory(long param_1,ulong *param_2)

{
  uint uVar1;
  uint uVar2;
  uint uVar3;
  int iVar4;
  int iVar5;
  undefined *__dest;
  char *pcVar6;
  undefined *__src;
  int iVar7;
  
  iVar5 = *(int *)(param_1 + 0x2c);
  uVar3 = *(uint *)(param_1 + 0x30);
  if (0x100 < iVar5 + uVar3) {
    pcVar6 = "cmd_factory: access size over";
LAB_00109430:
    jiritsu_cpp_logrec(0x81,pcVar6);
LAB_00109450:
    uVar3 = 0x201;
    goto LAB_00109454;
  }
  uVar2 = *(uint *)(param_1 + 0x28);
  uVar1 = uVar2 & 0xf;
  if (uVar1 == 0) {
    *param_2 = (ulong)uVar3;
  }
  else {
    if (uVar1 != 1) goto LAB_00109450;
    *param_2 = 0;
    if ((ulong)*(uint *)(param_1 + 4) - 0x10 < (ulong)uVar3) {
      pcVar6 = "cmd_factory: data not enogth";
      goto LAB_00109430;
    }
  }
  uVar2 = uVar2 & 0xf0;
  if (uVar2 == 0x20) {
    iVar7 = 0x200;
  }
  else if (uVar2 < 0x21) {
    iVar7 = 0;
    if (uVar2 != 0) {
      if (uVar2 != 0x10) goto LAB_00109450;
      iVar7 = 0x100;
    }
  }
  else {
    if (uVar2 != 0x30) goto LAB_00109450;
    iVar7 = 0x300;
  }
  iVar4 = osal_wai_sem_tmo(0x16f84f5,0xffffffff);
  if (iVar4 != 0) {
    jiritsu_cpp_logrec(0x81,"cmd_factory: wai_sem");
    uVar3 = 0x1d;
    goto LAB_00109454;
  }
  if (uVar1 == 0) {
    __src = &DAT_0014b850 + (uint)(iVar7 + iVar5);
    __dest = (undefined *)(param_1 + 0x1c);
LAB_00109544:
    memcpy(__dest,__src,(ulong)uVar3);
  }
  else if (uVar1 == 1) {
    __src = (undefined *)(param_1 + 0x34);
    __dest = &DAT_0014b850 + (uint)(iVar7 + iVar5);
    goto LAB_00109544;
  }
  iVar5 = osal_sig_sem(0x16f84f5);
  if (iVar5 == 0) {
    return 0;
  }
  jiritsu_cpp_logrec(0x81,"cmd_factory: sig_sem");
  uVar3 = 0x1e;
LAB_00109454:
  return uVar3 | 0x10000000;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0010943c | LAB_0010943c | b.ls 0x0010943c
  FROM: 00109424
STRING REF: 0011389f | cmd_factory: access size over
  FROM: 0010942c
DATA/GLOBAL REF: 0011389f | s_cmd_factory:_access_size_over_0011389f | add x1,x1,#0x89f
  FROM: 0010942c
CALL: cmd_factory [00109400] -> jiritsu_cpp_logrec [00106750]
  SITE: 00109434
DATA/GLOBAL REF: 00109450 | LAB_00109450 | b 0x00109450
  FROM: 00109438
DATA/GLOBAL REF: 0010946c | LAB_0010946c | b.eq 0x0010946c
  FROM: 00109444
DATA/GLOBAL REF: 00109498 | LAB_00109498 | b.eq 0x00109498
  FROM: 0010944c
DATA/GLOBAL REF: 001094f0 | LAB_001094f0 | b.eq 0x001094f0
  FROM: 0010947c
DATA/GLOBAL REF: 001094b8 | LAB_001094b8 | b.hi 0x001094b8
  FROM: 00109480
DATA/GLOBAL REF: 001094c4 | LAB_001094c4 | cbz w19,0x001094c4
  FROM: 00109484
DATA/GLOBAL REF: 00109450 | LAB_00109450 | b.ne 0x00109450
  FROM: 0010948c
DATA/GLOBAL REF: 001094c4 | LAB_001094c4 | b 0x001094c4
  FROM: 00109494
DATA/GLOBAL REF: 00109474 | LAB_00109474 | b.cs 0x00109474
  FROM: 001094a8
STRING REF: 001138bd | cmd_factory: data not enogth
  FROM: 001094b0
DATA/GLOBAL REF: 001138bd | s_cmd_factory:_data_not_enogth_001138bd | add x1,x1,#0x8bd
  FROM: 001094b0
DATA/GLOBAL REF: 00109430 | LAB_00109430 | b 0x00109430
  FROM: 001094b4
CALL: cmd_factory [00109400] -> osal_wai_sem_tmo [00106110]
  SITE: 001094d0
DATA/GLOBAL REF: 001094f8 | LAB_001094f8 | cbz w0,0x001094f8
  FROM: 001094d4
STRING REF: 001138da | cmd_factory: wai_sem
  FROM: 001094e0
DATA/GLOBAL REF: 001138da | s_cmd_factory:_wai_sem_001138da | add x1,x1,#0x8da
  FROM: 001094e0
DATA/GLOBAL REF: 00109454 | LAB_00109454 | b 0x00109454
  FROM: 001094ec
DATA/GLOBAL REF: 0010952c | LAB_0010952c | cbz w23,0x0010952c
  FROM: 001094f8
DATA/GLOBAL REF: 0010954c | LAB_0010954c | b.eq 0x0010954c
  FROM: 00109500
CALL: cmd_factory [00109400] -> osal_sig_sem [00106fb0]
  SITE: 0010950c
DATA/GLOBAL REF: 00109568 | LAB_00109568 | cbz w0,0x00109568
  FROM: 00109510
STRING REF: 001138ef | cmd_factory: sig_sem
  FROM: 0010951c
DATA/GLOBAL REF: 001138ef | s_cmd_factory:_sig_sem_001138ef | add x1,x1,#0x8ef
  FROM: 0010951c
CALL: cmd_factory [00109400] -> memcpy [00106080]
  SITE: 00109544
DATA/GLOBAL REF: 00109504 | LAB_00109504 | b 0x00109504
  FROM: 00109548
DATA/GLOBAL REF: 00109544 | LAB_00109544 | b 0x00109544
  FROM: 00109564
DATA/GLOBAL REF: 00109458 | LAB_00109458 | b 0x00109458
  FROM: 0010956c


##################################################
FUNCTION ANALYSIS
NAME: memset
ENTRY: 00106460
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106460, 0010646f]]
##################################################
THUNK TARGET: memset [EXTERNAL:00000014]

--- DECOMPILED SOURCE ---

/* WARNING: Unknown calling convention -- yet parameter storage is locked */

void * memset(void *__s,int __c,size_t __n)

{
  void *pvVar1;
  
  pvVar1 = (void *)(*(code *)PTR_memset_0014b228)(__s,__c);
  return pvVar1;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b228 | PTR_memset_0014b228 | ldr x17,[x16, #0x228]
  FROM: 00106464
CALL: memset [00106460] -> memset [0014c138]
  SITE: 0010646c


##################################################
FUNCTION ANALYSIS
NAME: __stack_chk_fail
ENTRY: 00106260
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106260, 0010626f]]
##################################################
THUNK TARGET: __stack_chk_fail [EXTERNAL:00000008]

--- DECOMPILED SOURCE ---

void __stack_chk_fail(void)

{
  (*(code *)PTR___stack_chk_fail_0014b128)();
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b128 | PTR___stack_chk_fail_0014b128 | ldr x17,[x16, #0x128]
  FROM: 00106264
CALL: __stack_chk_fail [00106260] -> __stack_chk_fail [0014c090]
  SITE: 0010626c


##################################################
FUNCTION ANALYSIS
NAME: sys_file_chk_exist
ENTRY: 00106170
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106170, 0010617f]]
##################################################
THUNK TARGET: sys_file_chk_exist [00108224]

--- DECOMPILED SOURCE ---

void sys_file_chk_exist(void)

{
  (*(code *)PTR_sys_file_chk_exist_0014b0b0)();
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b0b0 | PTR_sys_file_chk_exist_0014b0b0 | ldr x17,[x16, #0xb0]
  FROM: 00106174
CALL: sys_file_chk_exist [00106170] -> sys_file_chk_exist [00108224]
  SITE: 0010617c


##################################################
FUNCTION ANALYSIS
NAME: mode_file_read
ENTRY: 00106100
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106100, 0010610f]]
##################################################
THUNK TARGET: mode_file_read [00108178]

--- DECOMPILED SOURCE ---

void mode_file_read(char *param_1,char *param_2,int param_3)

{
  (*(code *)PTR_mode_file_read_0014b078)(param_1,param_2,param_3);
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b078 | PTR_mode_file_read_0014b078 | ldr x17,[x16, #0x78]
  FROM: 00106104
CALL: mode_file_read [00106100] -> mode_file_read [00108178]
  SITE: 0010610c


##################################################
FUNCTION ANALYSIS
NAME: sys_file_remove
ENTRY: 00106900
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106900, 0010690f]]
##################################################
THUNK TARGET: sys_file_remove [00108350]

--- DECOMPILED SOURCE ---

void sys_file_remove(void)

{
  (*(code *)PTR_sys_file_remove_0014b478)();
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b478 | PTR_sys_file_remove_0014b478 | ldr x17,[x16, #0x478]
  FROM: 00106904
CALL: sys_file_remove [00106900] -> sys_file_remove [00108350]
  SITE: 0010690c


##################################################
FUNCTION ANALYSIS
NAME: strcpy
ENTRY: 00106650
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106650, 0010665f]]
##################################################
THUNK TARGET: strcpy [EXTERNAL:0000001d]

--- DECOMPILED SOURCE ---

/* WARNING: Unknown calling convention -- yet parameter storage is locked */

char * strcpy(char *__dest,char *__src)

{
  char *pcVar1;
  
  pcVar1 = (char *)(*(code *)PTR_strcpy_0014b320)();
  return pcVar1;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b320 | PTR_strcpy_0014b320 | ldr x17,[x16, #0x320]
  FROM: 00106654
CALL: strcpy [00106650] -> strcpy [0014c1a8]
  SITE: 0010665c


##################################################
FUNCTION ANALYSIS
NAME: __snprintf_chk
ENTRY: 00106530
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106530, 0010653f]]
##################################################
THUNK TARGET: __snprintf_chk [EXTERNAL:0000001a]

--- DECOMPILED SOURCE ---

void __snprintf_chk(void)

{
  (*(code *)PTR___snprintf_chk_0014b290)();
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b290 | PTR___snprintf_chk_0014b290 | ldr x17,[x16, #0x290]
  FROM: 00106534
CALL: __snprintf_chk [00106530] -> __snprintf_chk [0014c180]
  SITE: 0010653c


##################################################
FUNCTION ANALYSIS
NAME: mode_file_write
ENTRY: 001061b0
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[001061b0, 001061bf]]
##################################################
THUNK TARGET: mode_file_write [001080b8]

--- DECOMPILED SOURCE ---

void mode_file_write(void)

{
  (*(code *)PTR_mode_file_write_0014b0d0)();
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b0d0 | PTR_mode_file_write_0014b0d0 | ldr x17,[x16, #0xd0]
  FROM: 001061b4
CALL: mode_file_write [001061b0] -> mode_file_write [001080b8]
  SITE: 001061bc


##################################################
FUNCTION ANALYSIS
NAME: sys_mount
ENTRY: 00106130
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106130, 0010613f]]
##################################################
THUNK TARGET: sys_mount [00108040]

--- DECOMPILED SOURCE ---

void sys_mount(void)

{
  (*(code *)PTR_sys_mount_0014b090)();
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b090 | PTR_sys_mount_0014b090 | ldr x17,[x16, #0x90]
  FROM: 00106134
CALL: sys_mount [00106130] -> sys_mount [00108040]
  SITE: 0010613c


##################################################
FUNCTION ANALYSIS
NAME: sys_dir_create
ENTRY: 00106700
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106700, 0010670f]]
##################################################
THUNK TARGET: sys_dir_create [00107908]

--- DECOMPILED SOURCE ---

void sys_dir_create(void)

{
  (*(code *)PTR_sys_dir_create_0014b378)();
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b378 | PTR_sys_dir_create_0014b378 | ldr x17,[x16, #0x378]
  FROM: 00106704
CALL: sys_dir_create [00106700] -> sys_dir_create [00107908]
  SITE: 0010670c


##################################################
FUNCTION ANALYSIS
NAME: sys_umount
ENTRY: 00107000
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00107000, 0010700f]]
##################################################
THUNK TARGET: umount [0010fc40]

--- DECOMPILED SOURCE ---

void libJiritsu::CFileAccess::sys_umount(char *param_1)

{
  (*(code *)PTR_sys_umount_0014b7f8)();
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b7f8 | PTR_sys_umount_0014b7f8 | ldr x17,[x16, #0x7f8]
  FROM: 00107004
CALL: sys_umount [00107000] -> sys_umount [00108058]
  SITE: 0010700c


##################################################
FUNCTION ANALYSIS
NAME: sys_media_mount
ENTRY: 00106370
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106370, 0010637f]]
##################################################
THUNK TARGET: sys_media_mount [0010abe0]

--- DECOMPILED SOURCE ---

void sys_media_mount(void)

{
  (*(code *)PTR_sys_media_mount_0014b1b0)();
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b1b0 | PTR_sys_media_mount_0014b1b0 | ldr x17,[x16, #0x1b0]
  FROM: 00106374
CALL: sys_media_mount [00106370] -> sys_media_mount [0010abe0]
  SITE: 0010637c


##################################################
FUNCTION ANALYSIS
NAME: FUN_00113148
ENTRY: 00113148
DEPTH: 1
THUNK: false
EXTERNAL: false
BODY: [[00113148, 00113157]]
##################################################

--- DECOMPILED SOURCE ---

int FUN_00113148(char *param_1,stat *param_2)

{
  int iVar1;
  
  iVar1 = __xstat(0,param_1,param_2);
  return iVar1;
}



--- INSTRUCTIONS / REFERENCES ---
CALL: FUN_00113148 [00113148] -> __xstat [00106d00]
  SITE: 00113154


##################################################
FUNCTION ANALYSIS
NAME: jiritsu_cpp_logrec
ENTRY: 00106750
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106750, 0010675f]]
##################################################
THUNK TARGET: jiritsu_cpp_logrec [001072f8]

--- DECOMPILED SOURCE ---

void jiritsu_cpp_logrec(uchar param_1,char *param_2)

{
  (*(code *)PTR_jiritsu_cpp_logrec_0014b3a0)(param_1);
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b3a0 | PTR_jiritsu_cpp_logrec_0014b3a0 | ldr x17,[x16, #0x3a0]
  FROM: 00106754
CALL: jiritsu_cpp_logrec [00106750] -> jiritsu_cpp_logrec [001072f8]
  SITE: 0010675c


##################################################
FUNCTION ANALYSIS
NAME: sys_rm_tree
ENTRY: 00106710
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106710, 0010671f]]
##################################################
THUNK TARGET: sys_rm_tree [00107b10]

--- DECOMPILED SOURCE ---

void sys_rm_tree(char *param_1)

{
  (*(code *)PTR_sys_rm_tree_0014b380)();
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b380 | PTR_sys_rm_tree_0014b380 | ldr x17,[x16, #0x380]
  FROM: 00106714
CALL: sys_rm_tree [00106710] -> sys_rm_tree [00107b10]
  SITE: 0010671c


##################################################
FUNCTION ANALYSIS
NAME: jiritsu_cpp_logrec
ENTRY: 00106150
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106150, 0010615f]]
##################################################
THUNK TARGET: jiritsu_cpp_logrec [00107360]

--- DECOMPILED SOURCE ---

void jiritsu_cpp_logrec(uchar param_1,char *param_2,uint param_3)

{
  (*(code *)PTR_jiritsu_cpp_logrec_0014b0a0)(param_1,param_2,param_3);
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b0a0 | PTR_jiritsu_cpp_logrec_0014b0a0 | ldr x17,[x16, #0xa0]
  FROM: 00106154
CALL: jiritsu_cpp_logrec [00106150] -> jiritsu_cpp_logrec [00107360]
  SITE: 0010615c


##################################################
FUNCTION ANALYSIS
NAME: stop
ENTRY: 00106560
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106560, 0010656f]]
##################################################
THUNK TARGET: stop [0010d2e8]

--- DECOMPILED SOURCE ---

void __thiscall IM_JIRITSU::CImJiritsu::stop(CImJiritsu *this)

{
  (*(code *)PTR_stop_0014b2a8)();
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b2a8 | PTR_stop_0014b2a8 | ldr x17,[x16, #0x2a8]
  FROM: 00106564
CALL: stop [00106560] -> stop [0010d2e8]
  SITE: 0010656c


##################################################
FUNCTION ANALYSIS
NAME: unlink
ENTRY: 00106780
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106780, 0010678f]]
##################################################
THUNK TARGET: unlink [EXTERNAL:00000023]

--- DECOMPILED SOURCE ---

/* WARNING: Unknown calling convention -- yet parameter storage is locked */

int unlink(char *__name)

{
  int iVar1;
  
  iVar1 = (*(code *)PTR_unlink_0014b3b8)((int)__name);
  return iVar1;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b3b8 | PTR_unlink_0014b3b8 | ldr x17,[x16, #0x3b8]
  FROM: 00106784
CALL: unlink [00106780] -> unlink [0014c1f8]
  SITE: 0010678c


##################################################
FUNCTION ANALYSIS
NAME: __errno_location
ENTRY: 00106bb0
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106bb0, 00106bbf]]
##################################################
THUNK TARGET: __errno_location [EXTERNAL:0000003a]

--- DECOMPILED SOURCE ---

/* WARNING: Unknown calling convention -- yet parameter storage is locked */

int * __errno_location(void)

{
  int *piVar1;
  
  piVar1 = (int *)(*(code *)PTR___errno_location_0014b5d0)();
  return piVar1;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b5d0 | PTR___errno_location_0014b5d0 | ldr x17,[x16, #0x5d0]
  FROM: 00106bb4
CALL: __errno_location [00106bb0] -> __errno_location [0014c300]
  SITE: 00106bbc


##################################################
FUNCTION ANALYSIS
NAME: open
ENTRY: 001062e0
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[001062e0, 001062ef]]
##################################################
THUNK TARGET: open [EXTERNAL:0000000c]

--- DECOMPILED SOURCE ---

/* WARNING: Unknown calling convention -- yet parameter storage is locked */

int open(char *__file,int __oflag,...)

{
  int iVar1;
  
  iVar1 = (*(code *)PTR_open_0014b168)((int)__file,__oflag);
  return iVar1;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b168 | PTR_open_0014b168 | ldr x17,[x16, #0x168]
  FROM: 001062e4
CALL: open [001062e0] -> open [0014c0c0]
  SITE: 001062ec


##################################################
FUNCTION ANALYSIS
NAME: close
ENTRY: 00106ca0
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106ca0, 00106caf]]
##################################################
THUNK TARGET: close [EXTERNAL:00000041]

--- DECOMPILED SOURCE ---

/* WARNING: Unknown calling convention -- yet parameter storage is locked */

int close(int __fd)

{
  int iVar1;
  
  iVar1 = (*(code *)PTR_close_0014b648)(__fd);
  return iVar1;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b648 | PTR_close_0014b648 | ldr x17,[x16, #0x648]
  FROM: 00106ca4
CALL: close [00106ca0] -> close [0014c348]
  SITE: 00106cac


##################################################
FUNCTION ANALYSIS
NAME: fdopendir
ENTRY: 00106940
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106940, 0010694f]]
##################################################
THUNK TARGET: fdopendir [EXTERNAL:0000002d]

--- DECOMPILED SOURCE ---

/* WARNING: Unknown calling convention -- yet parameter storage is locked */

DIR * fdopendir(int __fd)

{
  DIR *pDVar1;
  
  pDVar1 = (DIR *)(*(code *)PTR_fdopendir_0014b498)(__fd);
  return pDVar1;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b498 | PTR_fdopendir_0014b498 | ldr x17,[x16, #0x498]
  FROM: 00106944
CALL: fdopendir [00106940] -> fdopendir [0014c268]
  SITE: 0010694c


##################################################
FUNCTION ANALYSIS
NAME: readdir
ENTRY: 001068e0
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[001068e0, 001068ef]]
##################################################
THUNK TARGET: readdir [EXTERNAL:0000002a]

--- DECOMPILED SOURCE ---

/* WARNING: Unknown calling convention -- yet parameter storage is locked */

dirent * readdir(DIR *__dirp)

{
  dirent *pdVar1;
  
  pdVar1 = (dirent *)(*(code *)PTR_readdir_0014b468)();
  return pdVar1;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b468 | PTR_readdir_0014b468 | ldr x17,[x16, #0x468]
  FROM: 001068e4
CALL: readdir [001068e0] -> readdir [0014c248]
  SITE: 001068ec


##################################################
FUNCTION ANALYSIS
NAME: strlen
ENTRY: 00106220
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106220, 0010622f]]
##################################################
THUNK TARGET: strlen [EXTERNAL:00000006]

--- DECOMPILED SOURCE ---

/* WARNING: Unknown calling convention -- yet parameter storage is locked */

size_t strlen(char *__s)

{
  size_t sVar1;
  
  sVar1 = (*(code *)PTR_strlen_0014b108)();
  return sVar1;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b108 | PTR_strlen_0014b108 | ldr x17,[x16, #0x108]
  FROM: 00106224
CALL: strlen [00106220] -> strlen [0014c078]
  SITE: 0010622c


##################################################
FUNCTION ANALYSIS
NAME: jiritsu_cppdump_logrec
ENTRY: 00106a20
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106a20, 00106a2f]]
##################################################
THUNK TARGET: jiritsu_cppdump_logrec [00107298]

--- DECOMPILED SOURCE ---

void jiritsu_cppdump_logrec(uchar param_1,char *param_2,uchar *param_3,uint param_4)

{
  (*(code *)PTR_jiritsu_cppdump_logrec_0014b508)(param_1,param_2,param_3,param_4);
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b508 | PTR_jiritsu_cppdump_logrec_0014b508 | ldr x17,[x16, #0x508]
  FROM: 00106a24
CALL: jiritsu_cppdump_logrec [00106a20] -> jiritsu_cppdump_logrec [00107298]
  SITE: 00106a2c


##################################################
FUNCTION ANALYSIS
NAME: closedir
ENTRY: 001066c0
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[001066c0, 001066cf]]
##################################################
THUNK TARGET: closedir [EXTERNAL:00000020]

--- DECOMPILED SOURCE ---

/* WARNING: Unknown calling convention -- yet parameter storage is locked */

int closedir(DIR *__dirp)

{
  int iVar1;
  
  iVar1 = (*(code *)PTR_closedir_0014b358)((int)__dirp);
  return iVar1;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b358 | PTR_closedir_0014b358 | ldr x17,[x16, #0x358]
  FROM: 001066c4
CALL: closedir [001066c0] -> closedir [0014c1d0]
  SITE: 001066cc


##################################################
FUNCTION ANALYSIS
NAME: init
ENTRY: 00106d30
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106d30, 00106d3f]]
##################################################
THUNK TARGET: init [0010c4c4]

--- DECOMPILED SOURCE ---

void __thiscall IM_JIRITSU::CImJiritsu::init(CImJiritsu *this)

{
  (*(code *)PTR_init_0014b690)();
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b690 | PTR_init_0014b690 | ldr x17,[x16, #0x690]
  FROM: 00106d34
CALL: init [00106d30] -> init [0010c4c4]
  SITE: 00106d3c


##################################################
FUNCTION ANALYSIS
NAME: usleep
ENTRY: 00106b40
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106b40, 00106b4f]]
##################################################
THUNK TARGET: usleep [EXTERNAL:00000036]

--- DECOMPILED SOURCE ---

/* WARNING: Unknown calling convention -- yet parameter storage is locked */

int usleep(__useconds_t __useconds)

{
  int iVar1;
  
  iVar1 = (*(code *)PTR_usleep_0014b598)(__useconds);
  return iVar1;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b598 | PTR_usleep_0014b598 | ldr x17,[x16, #0x598]
  FROM: 00106b44
CALL: usleep [00106b40] -> usleep [0014c2d8]
  SITE: 00106b4c


##################################################
FUNCTION ANALYSIS
NAME: run
ENTRY: 00106660
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106660, 0010666f]]
##################################################
THUNK TARGET: run [0010d1c8]

--- DECOMPILED SOURCE ---

void __thiscall IM_JIRITSU::CImJiritsu::run(CImJiritsu *this,char *param_1)

{
  (*(code *)PTR_run_0014b328)();
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b328 | PTR_run_0014b328 | ldr x17,[x16, #0x328]
  FROM: 00106664
CALL: run [00106660] -> run [0010d1c8]
  SITE: 0010666c


##################################################
FUNCTION ANALYSIS
NAME: sys_set_timeofday
ENTRY: 00106820
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106820, 0010682f]]
##################################################
THUNK TARGET: sys_set_timeofday [001084ec]

--- DECOMPILED SOURCE ---

void sys_set_timeofday(void)

{
  (*(code *)PTR_sys_set_timeofday_0014b408)();
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b408 | PTR_sys_set_timeofday_0014b408 | ldr x17,[x16, #0x408]
  FROM: 00106824
CALL: sys_set_timeofday [00106820] -> sys_set_timeofday [001084ec]
  SITE: 0010682c


##################################################
FUNCTION ANALYSIS
NAME: osal_wai_sem_tmo
ENTRY: 00106110
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106110, 0010611f]]
##################################################
THUNK TARGET: osal_wai_sem_tmo [EXTERNAL:00000055]

--- DECOMPILED SOURCE ---

void osal_wai_sem_tmo(void)

{
  (*(code *)PTR_osal_wai_sem_tmo_0014b080)();
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b080 | PTR_osal_wai_sem_tmo_0014b080 | ldr x17,[x16, #0x80]
  FROM: 00106114
CALL: osal_wai_sem_tmo [00106110] -> osal_wai_sem_tmo [0014c028]
  SITE: 0010611c


##################################################
FUNCTION ANALYSIS
NAME: osal_sig_sem
ENTRY: 00106fb0
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106fb0, 00106fbf]]
##################################################
THUNK TARGET: osal_sig_sem [EXTERNAL:00000082]

--- DECOMPILED SOURCE ---

void osal_sig_sem(void)

{
  (*(code *)PTR_osal_sig_sem_0014b7d0)();
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b7d0 | PTR_osal_sig_sem_0014b7d0 | ldr x17,[x16, #0x7d0]
  FROM: 00106fb4
CALL: osal_sig_sem [00106fb0] -> osal_sig_sem [0014c428]
  SITE: 00106fbc


##################################################
FUNCTION ANALYSIS
NAME: memcpy
ENTRY: 00106080
DEPTH: 1
THUNK: true
EXTERNAL: false
BODY: [[00106080, 0010608f]]
##################################################
THUNK TARGET: memcpy [EXTERNAL:00000003]

--- DECOMPILED SOURCE ---

/* WARNING: Unknown calling convention -- yet parameter storage is locked */

void * memcpy(void *__dest,void *__src,size_t __n)

{
  void *pvVar1;
  
  pvVar1 = (void *)(*(code *)PTR_memcpy_0014b038)();
  return pvVar1;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b038 | PTR_memcpy_0014b038 | ldr x17,[x16, #0x38]
  FROM: 00106084
CALL: memcpy [00106080] -> memcpy [0014c018]
  SITE: 0010608c


##################################################
FUNCTION ANALYSIS
NAME: memset
ENTRY: EXTERNAL:00000014
DEPTH: 2
THUNK: false
EXTERNAL: true
BODY: [empty]

##################################################

--- DECOMPILED SOURCE ---
DECOMPILER ERROR: Exception while decompiling EXTERNAL:00000014: Cannot marshal address space: EXTERNAL


--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: memset
ENTRY: 0014c138
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[0014c138, 0014c138]]
##################################################
THUNK TARGET: memset [EXTERNAL:00000014]

--- DECOMPILED SOURCE ---

/* WARNING: Control flow encountered bad instruction data */
/* WARNING: Unknown calling convention -- yet parameter storage is locked */

void * memset(void *__s,int __c,size_t __n)

{
                    /* WARNING: Bad instruction - Truncating control flow here */
  halt_baddata();
}



--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: __stack_chk_fail
ENTRY: EXTERNAL:00000008
DEPTH: 2
THUNK: false
EXTERNAL: true
BODY: [empty]

##################################################

--- DECOMPILED SOURCE ---
DECOMPILER ERROR: Exception while decompiling EXTERNAL:00000008: Cannot marshal address space: EXTERNAL


--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: __stack_chk_fail
ENTRY: 0014c090
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[0014c090, 0014c090]]
##################################################
THUNK TARGET: __stack_chk_fail [EXTERNAL:00000008]

--- DECOMPILED SOURCE ---

/* WARNING: Control flow encountered bad instruction data */

void __stack_chk_fail(void)

{
                    /* WARNING: Bad instruction - Truncating control flow here */
  halt_baddata();
}



--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: sys_file_chk_exist
ENTRY: 00108224
DEPTH: 2
THUNK: false
EXTERNAL: false
BODY: [[00108224, 001082df]]
##################################################

--- DECOMPILED SOURCE ---

void sys_file_chk_exist(uchar *param_1)

{
  uint *puVar1;
  undefined8 uVar2;
  size_t sVar3;
  tag_FILE_INFO atStack_830 [2088];
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  puVar1 = (uint *)__errno_location();
  *puVar1 = 0;
  uVar2 = libJiritsu::CFileAccess::stat((char *)param_1,atStack_830);
  if ((int)uVar2 != 0) {
    uVar2 = 1;
    if (*puVar1 != 2) {
      jiritsu_cpp_logrec(0x84,"sys_file_chk_exist: stat errno = %d",*puVar1);
      sVar3 = strlen((char *)param_1);
      jiritsu_cppdump_logrec(0x84,"sys_file_chk_exist: stat file",param_1,(uint)sVar3);
      uVar2 = 0xffffffff;
    }
  }
  if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(uVar2,local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
  }
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014c0c8 | __stack_chk_guard | ldr x0,[x19, #0xf90]
  FROM: 0010823c
CALL: sys_file_chk_exist [00108224] -> __errno_location [00106bb0]
  SITE: 00108250
CALL: sys_file_chk_exist [00108224] -> stat [00106040]
  SITE: 00108264
DATA/GLOBAL REF: 001082b0 | LAB_001082b0 | cbz w0,0x001082b0
  FROM: 00108268
DATA/GLOBAL REF: 001082b0 | LAB_001082b0 | b.eq 0x001082b0
  FROM: 00108278
STRING REF: 0011336a | sys_file_chk_exist: stat errno = %d
  FROM: 00108280
DATA/GLOBAL REF: 0011336a | s_sys_file_chk_exist:_stat_errno_=_0011336a | add x1,x1,#0x36a
  FROM: 00108280
CALL: sys_file_chk_exist [00108224] -> jiritsu_cpp_logrec [00106150]
  SITE: 00108288
CALL: sys_file_chk_exist [00108224] -> strlen [00106220]
  SITE: 00108290
STRING REF: 0011338e | sys_file_chk_exist: stat file
  FROM: 001082a4
DATA/GLOBAL REF: 0011338e | s_sys_file_chk_exist:_stat_file_0011338e | add x1,x1,#0x38e
  FROM: 001082a4
CALL: sys_file_chk_exist [00108224] -> jiritsu_cppdump_logrec [00106a20]
  SITE: 001082a8
DATA/GLOBAL REF: 0014c0c8 | __stack_chk_guard | ldr x2,[x19]
  FROM: 001082b8
DATA/GLOBAL REF: 001082cc | LAB_001082cc | b.eq 0x001082cc
  FROM: 001082c4
CALL: sys_file_chk_exist [00108224] -> __stack_chk_fail [00106260]
  SITE: 001082c8


##################################################
FUNCTION ANALYSIS
NAME: mode_file_read
ENTRY: 00108178
DEPTH: 2
THUNK: false
EXTERNAL: false
BODY: [[00108178, 00108223]]
##################################################

--- DECOMPILED SOURCE ---

/* mode_file_read(char const*, char*, int) */

undefined8 mode_file_read(char *param_1,char *param_2,int param_3)

{
  int __fd;
  size_t sVar1;
  ssize_t sVar2;
  
  __fd = open(param_1,0);
  if (__fd < 0) {
    sVar1 = strlen(param_1);
    jiritsu_cppdump_logrec(0x81,"mode_file_read: open err file_path",(uchar *)param_1,(uint)sVar1);
  }
  else {
    memset(param_2,0,(long)param_3);
    sVar2 = read(__fd,param_2,(long)param_3);
    close(__fd);
    if (-1 < (int)sVar2) {
      return 0;
    }
    jiritsu_cpp_logrec(0x81,"mode_file_read: read err");
  }
  return 1;
}



--- INSTRUCTIONS / REFERENCES ---
CALL: mode_file_read [00108178] -> open [001062e0]
  SITE: 00108198
DATA/GLOBAL REF: 001081d4 | LAB_001081d4 | tbz w0,#0x1f,0x001081d4
  FROM: 0010819c
CALL: mode_file_read [00108178] -> strlen [00106220]
  SITE: 001081a4
STRING REF: 0011332e | mode_file_read: open err file_path
  FROM: 001081b4
DATA/GLOBAL REF: 0011332e | s_mode_file_read:_open_err_file_pa_0011332e | add x1,x1,#0x32e
  FROM: 001081b4
CALL: mode_file_read [00108178] -> jiritsu_cppdump_logrec [00106a20]
  SITE: 001081bc
CALL: mode_file_read [00108178] -> memset [00106460]
  SITE: 001081e4
CALL: mode_file_read [00108178] -> read [00106620]
  SITE: 001081f4
CALL: mode_file_read [00108178] -> close [00106ca0]
  SITE: 00108200
DATA/GLOBAL REF: 0010821c | LAB_0010821c | tbz w19,#0x1f,0x0010821c
  FROM: 00108204
STRING REF: 00113351 | mode_file_read: read err
  FROM: 00108210
DATA/GLOBAL REF: 00113351 | s_mode_file_read:_read_err_00113351 | add x1,x1,#0x351
  FROM: 00108210
CALL: mode_file_read [00108178] -> jiritsu_cpp_logrec [00106750]
  SITE: 00108214
DATA/GLOBAL REF: 001081c0 | LAB_001081c0 | b 0x001081c0
  FROM: 00108218
DATA/GLOBAL REF: 001081c4 | LAB_001081c4 | b 0x001081c4
  FROM: 00108220


##################################################
FUNCTION ANALYSIS
NAME: sys_file_remove
ENTRY: 00108350
DEPTH: 2
THUNK: false
EXTERNAL: false
BODY: [[00108350, 001083bf]]
##################################################

--- DECOMPILED SOURCE ---

int sys_file_remove(uchar *param_1)

{
  int iVar1;
  size_t sVar2;
  
  iVar1 = sys_file_chk_exist();
  if (iVar1 == 0) {
    iVar1 = libJiritsu::CFileAccess::remove((char *)param_1);
    if (iVar1 != 0) {
      jiritsu_cpp_logrec(0x81,"sys_file_remove:");
      sVar2 = strlen((char *)param_1);
      jiritsu_cppdump_logrec(0x81,"remove err file",param_1,(uint)sVar2);
    }
  }
  else {
    iVar1 = 0;
  }
  return iVar1;
}



--- INSTRUCTIONS / REFERENCES ---
CALL: sys_file_remove [00108350] -> sys_file_chk_exist [00106170]
  SITE: 00108360
DATA/GLOBAL REF: 001083b8 | LAB_001083b8 | cbnz w0,0x001083b8
  FROM: 00108364
CALL: sys_file_remove [00108350] -> remove [00106d20]
  SITE: 0010836c
DATA/GLOBAL REF: 001083a8 | LAB_001083a8 | cbz w0,0x001083a8
  FROM: 00108374
STRING REF: 001133cb | sys_file_remove:
  FROM: 0010837c
DATA/GLOBAL REF: 001133cb | s_sys_file_remove:_001133cb | add x1,x1,#0x3cb
  FROM: 0010837c
CALL: sys_file_remove [00108350] -> jiritsu_cpp_logrec [00106750]
  SITE: 00108384
CALL: sys_file_remove [00108350] -> strlen [00106220]
  SITE: 0010838c
STRING REF: 001133dc | remove err file
  FROM: 0010839c
DATA/GLOBAL REF: 001133dc | s_remove_err_file_001133dc | add x1,x1,#0x3dc
  FROM: 0010839c
CALL: sys_file_remove [00108350] -> jiritsu_cppdump_logrec [00106a20]
  SITE: 001083a4
DATA/GLOBAL REF: 001083a8 | LAB_001083a8 | b 0x001083a8
  FROM: 001083bc


##################################################
FUNCTION ANALYSIS
NAME: strcpy
ENTRY: EXTERNAL:0000001d
DEPTH: 2
THUNK: false
EXTERNAL: true
BODY: [empty]

##################################################

--- DECOMPILED SOURCE ---
DECOMPILER ERROR: Exception while decompiling EXTERNAL:0000001d: Cannot marshal address space: EXTERNAL


--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: strcpy
ENTRY: 0014c1a8
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[0014c1a8, 0014c1a8]]
##################################################
THUNK TARGET: strcpy [EXTERNAL:0000001d]

--- DECOMPILED SOURCE ---

/* WARNING: Control flow encountered bad instruction data */
/* WARNING: Unknown calling convention -- yet parameter storage is locked */

char * strcpy(char *__dest,char *__src)

{
                    /* WARNING: Bad instruction - Truncating control flow here */
  halt_baddata();
}



--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: __snprintf_chk
ENTRY: EXTERNAL:0000001a
DEPTH: 2
THUNK: false
EXTERNAL: true
BODY: [empty]

##################################################

--- DECOMPILED SOURCE ---
DECOMPILER ERROR: Exception while decompiling EXTERNAL:0000001a: Cannot marshal address space: EXTERNAL


--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: __snprintf_chk
ENTRY: 0014c180
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[0014c180, 0014c180]]
##################################################
THUNK TARGET: __snprintf_chk [EXTERNAL:0000001a]

--- DECOMPILED SOURCE ---

/* WARNING: Control flow encountered bad instruction data */

void __snprintf_chk(void)

{
                    /* WARNING: Bad instruction - Truncating control flow here */
  halt_baddata();
}



--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: mode_file_write
ENTRY: 001080b8
DEPTH: 2
THUNK: false
EXTERNAL: false
BODY: [[001080b8, 00108177]]
##################################################

--- DECOMPILED SOURCE ---

undefined8 mode_file_write(uchar *param_1,char *param_2)

{
  int __fd;
  size_t sVar1;
  ssize_t sVar2;
  
  __fd = open((char *)param_1,0x101242,0x124);
  if (__fd < 0) {
    sVar1 = strlen((char *)param_1);
    jiritsu_cppdump_logrec(0x81,"mode_file_write: open err file_path",param_1,(uint)sVar1);
  }
  else {
    sVar1 = strlen(param_2);
    sVar2 = write(__fd,param_2,sVar1);
    fsync(__fd);
    close(__fd);
    sync();
    sVar1 = strlen(param_2);
    if ((int)sVar1 == (int)sVar2) {
      return 0;
    }
    jiritsu_cpp_logrec(0x81,"mode_file_write: write err");
  }
  return 1;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 00101242 | __DT_SYMTAB[117].st_size+2 | movk w1,#0x10, LSL #16
  FROM: 001080d0
CALL: mode_file_write [001080b8] -> open [001062e0]
  SITE: 001080dc
DATA/GLOBAL REF: 00108118 | LAB_00108118 | tbz w0,#0x1f,0x00108118
  FROM: 001080e0
CALL: mode_file_write [001080b8] -> strlen [00106220]
  SITE: 001080e8
STRING REF: 001132ef | mode_file_write: open err file_path
  FROM: 001080f8
DATA/GLOBAL REF: 001132ef | s_mode_file_write:_open_err_file_p_001132ef | add x1,x1,#0x2ef
  FROM: 001080f8
CALL: mode_file_write [001080b8] -> jiritsu_cppdump_logrec [00106a20]
  SITE: 00108100
CALL: mode_file_write [001080b8] -> write [00106d40]
  SITE: 00108130
CALL: mode_file_write [001080b8] -> fsync [00106970]
  SITE: 0010813c
CALL: mode_file_write [001080b8] -> close [00106ca0]
  SITE: 00108144
CALL: mode_file_write [001080b8] -> sync [001063c0]
  SITE: 00108148
DATA/GLOBAL REF: 00108170 | LAB_00108170 | b.eq 0x00108170
  FROM: 00108158
STRING REF: 00113313 | mode_file_write: write err
  FROM: 00108164
DATA/GLOBAL REF: 00113313 | s_mode_file_write:_write_err_00113313 | add x1,x1,#0x313
  FROM: 00108164
CALL: mode_file_write [001080b8] -> jiritsu_cpp_logrec [00106750]
  SITE: 00108168
DATA/GLOBAL REF: 00108104 | LAB_00108104 | b 0x00108104
  FROM: 0010816c
DATA/GLOBAL REF: 00108108 | LAB_00108108 | b 0x00108108
  FROM: 00108174


##################################################
FUNCTION ANALYSIS
NAME: sys_mount
ENTRY: 00108040
DEPTH: 2
THUNK: false
EXTERNAL: false
BODY: [[00108040, 00108057]]
##################################################

--- DECOMPILED SOURCE ---

void sys_mount(char *param_1,char *param_2)

{
  libJiritsu::CFileAccess::mount(param_1,param_2,"vfat",0xc0ed0490,(void *)0x0);
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 001132ea | DAT_001132ea | add x2,x2,#0x2ea
  FROM: 00108050
CALL: sys_mount [00108040] -> mount [00106190]
  SITE: 00108054


##################################################
FUNCTION ANALYSIS
NAME: sys_dir_create
ENTRY: 00107908
DEPTH: 2
THUNK: false
EXTERNAL: false
BODY: [[00107908, 00107963]]
##################################################

--- DECOMPILED SOURCE ---

int sys_dir_create(uchar *param_1)

{
  int iVar1;
  size_t sVar2;
  
  iVar1 = libJiritsu::CFileAccess::mkdir((char *)param_1);
  if (iVar1 != 0) {
    jiritsu_cpp_logrec(0x81,"sys_dir_create:");
    sVar2 = strlen((char *)param_1);
    jiritsu_cppdump_logrec(0x81,"mkdir err dir",param_1,(uint)sVar2);
  }
  return iVar1;
}



--- INSTRUCTIONS / REFERENCES ---
CALL: sys_dir_create [00107908] -> mkdir [001065a0]
  SITE: 00107918
DATA/GLOBAL REF: 00107954 | LAB_00107954 | cbz w0,0x00107954
  FROM: 00107920
STRING REF: 00113211 | sys_dir_create:
  FROM: 00107928
DATA/GLOBAL REF: 00113211 | s_sys_dir_create:_00113211 | add x1,x1,#0x211
  FROM: 00107928
CALL: sys_dir_create [00107908] -> jiritsu_cpp_logrec [00106750]
  SITE: 00107930
CALL: sys_dir_create [00107908] -> strlen [00106220]
  SITE: 00107938
STRING REF: 00113221 | mkdir err dir
  FROM: 00107948
DATA/GLOBAL REF: 00113221 | s_mkdir_err_dir_00113221 | add x1,x1,#0x221
  FROM: 00107948
CALL: sys_dir_create [00107908] -> jiritsu_cppdump_logrec [00106a20]
  SITE: 00107950


##################################################
FUNCTION ANALYSIS
NAME: umount
ENTRY: 0010fc40
DEPTH: 2
THUNK: false
EXTERNAL: false
BODY: [[0010fc40, 0010fcdb] [0010fce0, 0010fdff] [0010fe3c, 0010fe6b]]
##################################################

--- DECOMPILED SOURCE ---

/* libJiritsu::CFileAccess::umount(char const*) */

undefined8 libJiritsu::CFileAccess::umount(char *param_1)

{
  undefined *puVar1;
  undefined *puVar2;
  int iVar3;
  runtime_error *prVar4;
  int *piVar5;
  tag_DEVICE_INFO local_38 [24];
  undefined8 local_20;
  undefined8 uStack_18;
  undefined4 local_10;
  undefined1 local_c;
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  iVar3 = strncmp(param_1,"/mnt",4);
  if (iVar3 == 0) {
    local_20 = 0;
    uStack_18 = 0;
    local_10 = 0;
    local_c = 0;
                    /* try { // try from 0010fc8c to 0010fc8f has its CatchHandler @ 0010fcdc */
    iVar3 = mountInfoLoad(local_38);
    if (iVar3 < 0) {
      prVar4 = (runtime_error *)__cxa_allocate_exception(0x18);
                    /* try { // try from 0010fcac to 0010fcaf has its CatchHandler @ 0010fe00 */
      std::runtime_error::runtime_error(prVar4,"mountInfoLoad error.");
      *(int *)(prVar4 + 0x10) = iVar3;
      puVar1 = PTR__FileAccessException_0014af80;
      *(undefined **)prVar4 = PTR_vtable_0014af78 + 0x10;
                    /* WARNING: Subroutine does not return */
                    /* try { // try from 0010fcd8 to 0010fceb has its CatchHandler @ 0010fcdc */
      __cxa_throw(prVar4,PTR_typeinfo_0014afc8,puVar1);
    }
    iVar3 = Fsys_Unmount(local_38[0],0);
    if ((iVar3 != 0) && (iVar3 != -0x7fffffcf)) {
      prVar4 = (runtime_error *)__cxa_allocate_exception(0x18);
                    /* try { // try from 0010fd18 to 0010fd1b has its CatchHandler @ 0010fe28 */
      std::runtime_error::runtime_error(prVar4,"[Fsys]Fsys_Unmount error.");
      *(int *)(prVar4 + 0x10) = iVar3;
      puVar2 = PTR_typeinfo_0014afc8;
      puVar1 = PTR__FileAccessException_0014af80;
      *(undefined **)prVar4 = PTR_vtable_0014af78 + 0x10;
                    /* WARNING: Subroutine does not return */
                    /* try { // try from 0010fd44 to 0010fd4b has its CatchHandler @ 0010fcdc */
      __cxa_throw(prVar4,puVar2,puVar1);
    }
    iVar3 = mountInfoDelete();
    if (iVar3 < 0) {
      prVar4 = (runtime_error *)__cxa_allocate_exception(0x18);
                    /* try { // try from 0010fd68 to 0010fd6b has its CatchHandler @ 0010fe2c */
      std::runtime_error::runtime_error(prVar4,"mountInfoDelete error.");
      *(int *)(prVar4 + 0x10) = iVar3;
      puVar1 = PTR__FileAccessException_0014af80;
      *(undefined **)prVar4 = PTR_vtable_0014af78 + 0x10;
                    /* WARNING: Subroutine does not return */
                    /* try { // try from 0010fd94 to 0010fd97 has its CatchHandler @ 0010fcdc */
      __cxa_throw(prVar4,PTR_typeinfo_0014afc8,puVar1);
    }
  }
  else {
    iVar3 = ::umount(param_1);
    if ((iVar3 != 0) && (piVar5 = __errno_location(), *piVar5 != 0x16)) {
      prVar4 = (runtime_error *)__cxa_allocate_exception(0x18);
      iVar3 = *piVar5;
                    /* try { // try from 0010fdd0 to 0010fdd3 has its CatchHandler @ 0010fe30 */
      std::runtime_error::runtime_error(prVar4,"[POSIX]umount error.");
      *(int *)(prVar4 + 0x10) = iVar3;
      puVar2 = PTR_typeinfo_0014afc8;
      puVar1 = PTR__FileAccessException_0014af80;
      *(undefined **)prVar4 = PTR_vtable_0014af78 + 0x10;
                    /* WARNING: Subroutine does not return */
                    /* try { // try from 0010fdfc to 0010fdff has its CatchHandler @ 0010fcdc */
      __cxa_throw(prVar4,puVar2,puVar1);
    }
  }
  if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
  }
  return 0;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014af90 | PTR___stack_chk_guard_0014af90 | ldr x1,[x20, #0xf90]
  FROM: 0010fc54
DATA/GLOBAL REF: 0014c0c8 | __stack_chk_guard | ldr x2,[x1]
  FROM: 0010fc5c
DATA/GLOBAL REF: 00113754 | DAT_00113754 | add x1,x1,#0x754
  FROM: 0010fc70
CALL: umount [0010fc40] -> strncmp [001068b0]
  SITE: 0010fc74
DATA/GLOBAL REF: 0010fd98 | LAB_0010fd98 | cbnz w0,0x0010fd98
  FROM: 0010fc78
CALL: umount [0010fc40] -> mountInfoLoad [00106a60]
  SITE: 0010fc8c
DATA/GLOBAL REF: 0010fce0 | LAB_0010fce0 | tbz w0,#0x1f,0x0010fce0
  FROM: 0010fc94
CALL: umount [0010fc40] -> __cxa_allocate_exception [001063b0]
  SITE: 0010fc9c
STRING REF: 001372c8 | mountInfoLoad error.
  FROM: 0010fca8
DATA/GLOBAL REF: 001372c8 | s_mountInfoLoad_error._001372c8 | add x1,x1,#0x2c8
  FROM: 0010fca8
CALL: umount [0010fc40] -> runtime_error [00106f90]
  SITE: 0010fcac
DATA/GLOBAL REF: 0014af78 | PTR_vtable_0014af78 | ldr x1,[x1, #0xf78]
  FROM: 0010fcc0
DATA/GLOBAL REF: 0014af80 | PTR_~FileAccessException_0014af80 | ldr x2,[x2, #0xf80]
  FROM: 0010fcc4
DATA/GLOBAL REF: 0010f520 | ~FileAccessException | ldr x2,[x2, #0xf80]
  FROM: 0010fcc4
DATA/GLOBAL REF: 0014ad38 | PTR_~FileAccessException_0014ad38 | str x1,[x22]
  FROM: 0010fccc
DATA/GLOBAL REF: 0014afc8 | PTR_typeinfo_0014afc8 | ldr x1,[x1, #0xfc8]
  FROM: 0010fcd4
DATA/GLOBAL REF: 0014ad10 | typeinfo | ldr x1,[x1, #0xfc8]
  FROM: 0010fcd4
CALL: umount [0010fc40] -> __cxa_throw [00106ed0]
  SITE: 0010fcd8
CALL: umount [0010fc40] -> Fsys_Unmount [00106400]
  SITE: 0010fce8
DATA/GLOBAL REF: 0010fd48 | LAB_0010fd48 | cbz w0,0x0010fd48
  FROM: 0010fcf0
DATA/GLOBAL REF: 0010fd48 | LAB_0010fd48 | b.eq 0x0010fd48
  FROM: 0010fd00
STRING REF: 001372dd | [Fsys]Fsys_Unmount error.
  FROM: 0010fd14
DATA/GLOBAL REF: 001372dd | s_[Fsys]Fsys_Unmount_error._001372dd | add x1,x1,#0x2dd
  FROM: 0010fd14
DATA/GLOBAL REF: 0014af78 | PTR_vtable_0014af78 | ldr x0,[x0, #0xf78]
  FROM: 0010fd2c
DATA/GLOBAL REF: 0014ad38 | PTR_~FileAccessException_0014ad38 | str x0,[x22]
  FROM: 0010fd3c
CALL: umount [0010fc40] -> mountInfoDelete [00106e80]
  SITE: 0010fd48
DATA/GLOBAL REF: 0010fe3c | LAB_0010fe3c | tbz w0,#0x1f,0x0010fe3c
  FROM: 0010fd50
STRING REF: 001372f7 | mountInfoDelete error.
  FROM: 0010fd64
DATA/GLOBAL REF: 001372f7 | s_mountInfoDelete_error._001372f7 | add x1,x1,#0x2f7
  FROM: 0010fd64
CALL: umount [0010fc40] -> umount [00106cc0]
  SITE: 0010fd9c
DATA/GLOBAL REF: 0010fe3c | LAB_0010fe3c | cbz w0,0x0010fe3c
  FROM: 0010fda0
CALL: umount [0010fc40] -> __errno_location [00106bb0]
  SITE: 0010fda4
DATA/GLOBAL REF: 0010fe3c | LAB_0010fe3c | b.eq 0x0010fe3c
  FROM: 0010fdb4
STRING REF: 0013730e | [POSIX]umount error.
  FROM: 0010fdcc
DATA/GLOBAL REF: 0013730e | s_[POSIX]umount_error._0013730e | add x1,x1,#0x30e
  FROM: 0010fdcc
DATA/GLOBAL REF: 0010fe58 | LAB_0010fe58 | b.eq 0x0010fe58
  FROM: 0010fe50
CALL: umount [0010fc40] -> __stack_chk_fail [00106260]
  SITE: 0010fe54


##################################################
FUNCTION ANALYSIS
NAME: sys_umount
ENTRY: 00108058
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[00108058, 0010805b]]
##################################################
THUNK TARGET: umount [0010fc40]

--- DECOMPILED SOURCE ---

void libJiritsu::CFileAccess::sys_umount(char *param_1)

{
  (*(code *)PTR_umount_0014b650)();
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 00106cb0 | umount | b 0x00106cb0
  FROM: 00108058


##################################################
FUNCTION ANALYSIS
NAME: sys_media_mount
ENTRY: 0010abe0
DEPTH: 2
THUNK: false
EXTERNAL: false
BODY: [[0010abe0, 0010adb7]]
##################################################

--- DECOMPILED SOURCE ---

void sys_media_mount(int param_1,char param_2)

{
  char cVar1;
  int iVar2;
  uint uVar3;
  ulong uVar4;
  bool local_209;
  undefined8 local_208;
  undefined8 uStack_200;
  undefined8 local_1f8;
  undefined8 uStack_1f0;
  undefined8 local_1e8;
  undefined8 uStack_1e0;
  undefined8 local_1d8;
  undefined8 uStack_1d0;
  undefined8 local_1c8;
  undefined8 uStack_1c0;
  undefined8 local_1b8;
  undefined8 uStack_1b0;
  undefined8 local_1a8;
  undefined8 uStack_1a0;
  undefined8 local_198;
  undefined8 uStack_190;
  undefined8 local_188;
  undefined8 uStack_180;
  undefined8 local_178;
  undefined8 uStack_170;
  undefined8 local_168;
  undefined8 uStack_160;
  undefined8 local_158;
  undefined8 uStack_150;
  undefined8 local_148;
  undefined8 uStack_140;
  undefined8 local_138;
  undefined8 uStack_130;
  undefined8 local_128;
  undefined8 uStack_120;
  undefined8 local_118;
  undefined8 uStack_110;
  undefined8 local_108;
  undefined8 uStack_100;
  undefined1 auStack_f8 [240];
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  local_208 = 0;
  uStack_200 = 0;
  local_108 = 0;
  uStack_100 = 0;
  local_1f8 = 0;
  uStack_1f0 = 0;
  local_1e8 = 0;
  uStack_1e0 = 0;
  local_1d8 = 0;
  uStack_1d0 = 0;
  local_1c8 = 0;
  uStack_1c0 = 0;
  local_1b8 = 0;
  uStack_1b0 = 0;
  local_1a8 = 0;
  uStack_1a0 = 0;
  local_198 = 0;
  uStack_190 = 0;
  memset(auStack_f8,0,0xef);
  local_209 = false;
  local_188 = 0;
  uStack_180 = 0;
  local_148 = 0;
  uStack_140 = 0;
  local_138 = 0;
  uStack_130 = 0;
  local_128 = 0;
  uStack_120 = 0;
  local_118 = 0;
  uStack_110 = 0;
  local_178 = 0;
  uStack_170 = 0;
  local_168 = 0;
  uStack_160 = 0;
  local_158 = 0;
  uStack_150 = 0;
  if (param_2 == '\0') {
    iVar2 = libJiritsu::CFileAccess::sys_umount("/mnt");
    if (iVar2 == 0) {
      cVar1 = UnmountMedia(param_1);
      if (cVar1 != '\0') goto LAB_0010acf4;
LAB_0010ad88:
      uVar3 = 3;
    }
    else {
      uVar3 = 5;
    }
  }
  else {
    uVar4 = sys_media_status(param_1,&local_209);
    if ((int)uVar4 != 0) goto LAB_0010acf8;
    if (local_209 != false) {
      cVar1 = MountMedia(param_1,&local_188,0x80,&local_208);
      if (cVar1 == '\0') goto LAB_0010ad88;
      __snprintf_chk(&local_108,0xff,1,0xff,&DAT_00113c80,&local_208);
      iVar2 = sys_selection_mount(&local_108,&local_188,&DAT_00113754);
      if (iVar2 != 0) {
        __snprintf_chk(&local_108,0xff,1,0xff,&DAT_00113c84,&local_208);
        iVar2 = sys_selection_mount(&local_108,&local_188,&DAT_00113754);
        if ((iVar2 != 0) &&
           (iVar2 = sys_selection_mount(&local_208,&local_188,&DAT_00113754), iVar2 != 0)) {
          uVar3 = 4;
          goto LAB_0010ad60;
        }
      }
LAB_0010acf4:
      uVar4 = 0;
      goto LAB_0010acf8;
    }
    uVar3 = 0x20;
  }
LAB_0010ad60:
  uVar4 = (ulong)(uVar3 | 0x10000000);
LAB_0010acf8:
  if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(uVar4,PTR___stack_chk_guard_0014af90,
                     local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
  }
  return;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014af90 | PTR___stack_chk_guard_0014af90 | ldr x0,[x23, #0xf90]
  FROM: 0010ac00
CALL: sys_media_mount [0010abe0] -> memset [00106460]
  SITE: 0010ac44
DATA/GLOBAL REF: 0010ad68 | LAB_0010ad68 | cbz w21,0x0010ad68
  FROM: 0010ac70
CALL: sys_media_mount [0010abe0] -> sys_media_status [00106240]
  SITE: 0010ac7c
DATA/GLOBAL REF: 0010acf8 | LAB_0010acf8 | cbnz w0,0x0010acf8
  FROM: 0010ac80
DATA/GLOBAL REF: 0010ad90 | LAB_0010ad90 | cbz w0,0x0010ad90
  FROM: 0010ac88
CALL: sys_media_mount [0010abe0] -> MountMedia [001067d0]
  SITE: 0010aca8
DATA/GLOBAL REF: 0010ad88 | LAB_0010ad88 | b.eq 0x0010ad88
  FROM: 0010acb0
DATA/GLOBAL REF: 00113c80 | DAT_00113c80 | add x4,x4,#0xc80
  FROM: 0010acbc
CALL: sys_media_mount [0010abe0] -> __snprintf_chk [00106530]
  SITE: 0010acd8
DATA/GLOBAL REF: 00113754 | DAT_00113754 | mov x2,x19
  FROM: 0010ace4
CALL: sys_media_mount [0010abe0] -> sys_selection_mount [00106300]
  SITE: 0010acec
DATA/GLOBAL REF: 0010ad14 | LAB_0010ad14 | cbnz w0,0x0010ad14
  FROM: 0010acf0
DATA/GLOBAL REF: 0014af90 | PTR___stack_chk_guard_0014af90 | ldr x1,[x23, #0xf90]
  FROM: 0010acf8
DATA/GLOBAL REF: 0014c0c8 | __stack_chk_guard | ldr x1,[x23, #0xf90]
  FROM: 0010acf8
DATA/GLOBAL REF: 0014c0c8 | __stack_chk_guard | ldr x3,[x1]
  FROM: 0010ad00
DATA/GLOBAL REF: 0010ada0 | LAB_0010ada0 | b.eq 0x0010ada0
  FROM: 0010ad0c
CALL: sys_media_mount [0010abe0] -> __stack_chk_fail [00106260]
  SITE: 0010ad10
DATA/GLOBAL REF: 00113c84 | DAT_00113c84 | add x4,x4,#0xc84
  FROM: 0010ad1c
DATA/GLOBAL REF: 0010acf4 | LAB_0010acf4 | cbz w0,0x0010acf4
  FROM: 0010ad44
DATA/GLOBAL REF: 0010acf8 | LAB_0010acf8 | b 0x0010acf8
  FROM: 0010ad64
DATA/GLOBAL REF: 00113754 | DAT_00113754 | add x0,x0,#0x754
  FROM: 0010ad6c
CALL: sys_media_mount [0010abe0] -> sys_umount [00107000]
  SITE: 0010ad70
DATA/GLOBAL REF: 0010ad98 | LAB_0010ad98 | cbnz w0,0x0010ad98
  FROM: 0010ad74
CALL: sys_media_mount [0010abe0] -> UnmountMedia [00106e50]
  SITE: 0010ad7c
DATA/GLOBAL REF: 0010acf4 | LAB_0010acf4 | b.ne 0x0010acf4
  FROM: 0010ad84
DATA/GLOBAL REF: 0010ad60 | LAB_0010ad60 | b 0x0010ad60
  FROM: 0010ad8c


##################################################
FUNCTION ANALYSIS
NAME: __xstat
ENTRY: 00106d00
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[00106d00, 00106d0f]]
##################################################
THUNK TARGET: __xstat [EXTERNAL:00000044]

--- DECOMPILED SOURCE ---

/* WARNING: Unknown calling convention -- yet parameter storage is locked */

int __xstat(int __ver,char *__filename,stat *__stat_buf)

{
  int iVar1;
  
  iVar1 = (*(code *)PTR___xstat_0014b678)(__ver);
  return iVar1;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014b678 | PTR___xstat_0014b678 | ldr x17,[x16, #0x678]
  FROM: 00106d04
CALL: __xstat [00106d00] -> __xstat [0014c360]
  SITE: 00106d0c


##################################################
FUNCTION ANALYSIS
NAME: jiritsu_cpp_logrec
ENTRY: 001072f8
DEPTH: 2
THUNK: false
EXTERNAL: false
BODY: [[001072f8, 0010735f]]
##################################################

--- DECOMPILED SOURCE ---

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



--- INSTRUCTIONS / REFERENCES ---
CALL: jiritsu_cpp_logrec [001072f8] -> jiritsu_logrec [00107030]
  SITE: 00107338
DATA/GLOBAL REF: 00107354 | LAB_00107354 | b.eq 0x00107354
  FROM: 0010734c
CALL: jiritsu_cpp_logrec [001072f8] -> __stack_chk_fail [00106260]
  SITE: 00107350


##################################################
FUNCTION ANALYSIS
NAME: sys_rm_tree
ENTRY: 00107b10
DEPTH: 2
THUNK: false
EXTERNAL: false
BODY: [[00107b10, 00107d0f]]
##################################################

--- DECOMPILED SOURCE ---

/* sys_rm_tree(char const*) */

int sys_rm_tree(char *param_1)

{
  int iVar1;
  DIR *__dirp;
  dirent *pdVar2;
  size_t sVar3;
  int *piVar4;
  char *pcVar5;
  uint uVar6;
  uchar auStack_1008 [4096];
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  if (param_1 == (char *)0x0) {
    iVar1 = -1;
    jiritsu_cpp_logrec(0x81,"sys_rm_tree: path");
  }
  else {
    __dirp = opendir(param_1);
    if (__dirp == (DIR *)0x0) {
      piVar4 = __errno_location();
      iVar1 = *piVar4;
      jiritsu_cpp_logrec(0x81,"sys_rm_tree: opendir");
      sVar3 = strlen(param_1);
      jiritsu_cppdump_logrec(0x81,"sys_rm_tree: opendir: %s",(uchar *)param_1,(uint)sVar3);
    }
    else {
      do {
        while( true ) {
          do {
            pdVar2 = readdir(__dirp);
            if (pdVar2 == (dirent *)0x0) {
              iVar1 = 0;
              closedir(__dirp);
              goto LAB_00107b60;
            }
          } while ((pdVar2->d_name[0] == '.') &&
                  ((sVar3 = strlen(pdVar2->d_name), sVar3 == 1 || (pdVar2->d_name[1] == '.'))));
          __snprintf_chk(auStack_1008,0x1000,1,0x1000,"%s/%s",param_1,pdVar2->d_name);
          if (pdVar2->d_type != '\x04') break;
          iVar1 = sys_rm_tree((char *)auStack_1008);
          if (iVar1 != 0) goto LAB_00107c10;
          iVar1 = rmdir((char *)auStack_1008);
          if (iVar1 != 0) {
            piVar4 = __errno_location();
            iVar1 = *piVar4;
            jiritsu_cpp_logrec(0x81,"sys_rm_tree: rmdir");
            sVar3 = strlen((char *)auStack_1008);
            uVar6 = (uint)sVar3;
            pcVar5 = "sys_rm_tree: rmdir: %s";
            goto LAB_00107c94;
          }
        }
        iVar1 = unlink((char *)auStack_1008);
      } while (iVar1 == 0);
      piVar4 = __errno_location();
      iVar1 = *piVar4;
      jiritsu_cpp_logrec(0x81,"sys_rm_tree: unlink");
      sVar3 = strlen((char *)auStack_1008);
      uVar6 = (uint)sVar3;
      pcVar5 = "sys_rm_tree: unlink: %s";
LAB_00107c94:
      jiritsu_cppdump_logrec(0x81,pcVar5,auStack_1008,uVar6);
LAB_00107c10:
      closedir(__dirp);
    }
  }
LAB_00107b60:
  if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(PTR___stack_chk_guard_0014af90,
                     local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
  }
  return iVar1;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014af90 | PTR___stack_chk_guard_0014af90 | ldr x2,[x1, #0xf90]
  FROM: 00107b24
DATA/GLOBAL REF: 0014c0c8 | __stack_chk_guard | ldr x2,[x1, #0xf90]
  FROM: 00107b24
DATA/GLOBAL REF: 0014c0c8 | __stack_chk_guard | ldr x3,[x2]
  FROM: 00107b3c
DATA/GLOBAL REF: 00107b7c | LAB_00107b7c | cbnz x0,0x00107b7c
  FROM: 00107b48
STRING REF: 0011322f | sys_rm_tree: path
  FROM: 00107b58
DATA/GLOBAL REF: 0011322f | s_sys_rm_tree:_path_0011322f | add x1,x1,#0x22f
  FROM: 00107b58
CALL: sys_rm_tree [00107b10] -> jiritsu_cpp_logrec [00106750]
  SITE: 00107b5c
DATA/GLOBAL REF: 0014af90 | PTR___stack_chk_guard_0014af90 | ldr x0,[x25, #0xf90]
  FROM: 00107b60
DATA/GLOBAL REF: 0014c0c8 | __stack_chk_guard | ldr x0,[x25, #0xf90]
  FROM: 00107b60
DATA/GLOBAL REF: 0014c0c8 | __stack_chk_guard | ldr x2,[x0]
  FROM: 00107b68
DATA/GLOBAL REF: 00107cec | LAB_00107cec | b.eq 0x00107cec
  FROM: 00107b74
CALL: sys_rm_tree [00107b10] -> __stack_chk_fail [00106260]
  SITE: 00107b78
CALL: sys_rm_tree [00107b10] -> opendir [001069b0]
  SITE: 00107b80
DATA/GLOBAL REF: 00107c1c | LAB_00107c1c | cbz x0,0x00107c1c
  FROM: 00107b88
CALL: sys_rm_tree [00107b10] -> readdir [001068e0]
  SITE: 00107b9c
DATA/GLOBAL REF: 00107cdc | LAB_00107cdc | cbz x0,0x00107cdc
  FROM: 00107ba4
DATA/GLOBAL REF: 00107bd4 | LAB_00107bd4 | b.ne 0x00107bd4
  FROM: 00107bb4
CALL: sys_rm_tree [00107b10] -> strlen [00106220]
  SITE: 00107bbc
DATA/GLOBAL REF: 00107b98 | LAB_00107b98 | b.eq 0x00107b98
  FROM: 00107bc4
STRING REF: 0011326f | %s/%s
  FROM: 00107be0
DATA/GLOBAL REF: 0011326f | s_%s/%s_0011326f | mov x4,x22
  FROM: 00107be0
CALL: sys_rm_tree [00107b10] -> __snprintf_chk [00106530]
  SITE: 00107bf0
DATA/GLOBAL REF: 00107ca0 | LAB_00107ca0 | b.ne 0x00107ca0
  FROM: 00107c00
CALL: sys_rm_tree [00107b10] -> sys_rm_tree [00107b10]
  SITE: 00107c04
DATA/GLOBAL REF: 00107c58 | LAB_00107c58 | cbz w0,0x00107c58
  FROM: 00107c0c
CALL: sys_rm_tree [00107b10] -> closedir [001066c0]
  SITE: 00107c14
DATA/GLOBAL REF: 00107b60 | LAB_00107b60 | b 0x00107b60
  FROM: 00107c18
CALL: sys_rm_tree [00107b10] -> __errno_location [00106bb0]
  SITE: 00107c1c
STRING REF: 00113241 | sys_rm_tree: opendir
  FROM: 00107c28
DATA/GLOBAL REF: 00113241 | s_sys_rm_tree:_opendir_00113241 | add x1,x1,#0x241
  FROM: 00107c28
STRING REF: 00113256 | sys_rm_tree: opendir: %s
  FROM: 00107c4c
DATA/GLOBAL REF: 00113256 | s_sys_rm_tree:_opendir:_%s_00113256 | add x1,x1,#0x256
  FROM: 00107c4c
CALL: sys_rm_tree [00107b10] -> jiritsu_cppdump_logrec [00106a20]
  SITE: 00107c50
CALL: sys_rm_tree [00107b10] -> rmdir [00107010]
  SITE: 00107c5c
DATA/GLOBAL REF: 00107b98 | LAB_00107b98 | cbz w0,0x00107b98
  FROM: 00107c60
STRING REF: 00113275 | sys_rm_tree: rmdir
  FROM: 00107c70
DATA/GLOBAL REF: 00113275 | s_sys_rm_tree:_rmdir_00113275 | add x1,x1,#0x275
  FROM: 00107c70
STRING REF: 00113288 | sys_rm_tree: rmdir: %s
  FROM: 00107c90
DATA/GLOBAL REF: 00113288 | s_sys_rm_tree:_rmdir:_%s_00113288 | add x1,x1,#0x288
  FROM: 00107c90
DATA/GLOBAL REF: 00107c10 | LAB_00107c10 | b 0x00107c10
  FROM: 00107c9c
CALL: sys_rm_tree [00107b10] -> unlink [00106780]
  SITE: 00107ca0
STRING REF: 0011329f | sys_rm_tree: unlink
  FROM: 00107cb4
DATA/GLOBAL REF: 0011329f | s_sys_rm_tree:_unlink_0011329f | add x1,x1,#0x29f
  FROM: 00107cb4
STRING REF: 001132b3 | sys_rm_tree: unlink: %s
  FROM: 00107cd4
DATA/GLOBAL REF: 001132b3 | s_sys_rm_tree:_unlink:_%s_001132b3 | add x1,x1,#0x2b3
  FROM: 00107cd4
DATA/GLOBAL REF: 00107c94 | LAB_00107c94 | b 0x00107c94
  FROM: 00107cd8


##################################################
FUNCTION ANALYSIS
NAME: jiritsu_cpp_logrec
ENTRY: 00107360
DEPTH: 2
THUNK: false
EXTERNAL: false
BODY: [[00107360, 001073d3]]
##################################################

--- DECOMPILED SOURCE ---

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



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014c0c8 | __stack_chk_guard | ldr x3,[x19]
  FROM: 00107384
CALL: jiritsu_cpp_logrec [00107360] -> jiritsu_logrec [00107030]
  SITE: 001073ac
DATA/GLOBAL REF: 001073c8 | LAB_001073c8 | b.eq 0x001073c8
  FROM: 001073c0
CALL: jiritsu_cpp_logrec [00107360] -> __stack_chk_fail [00106260]
  SITE: 001073c4


##################################################
FUNCTION ANALYSIS
NAME: stop
ENTRY: 0010d2e8
DEPTH: 2
THUNK: false
EXTERNAL: false
BODY: [[0010d2e8, 0010d39b]]
##################################################

--- DECOMPILED SOURCE ---

/* IM_JIRITSU::CImJiritsu::stop() */

undefined4 __thiscall IM_JIRITSU::CImJiritsu::stop(CImJiritsu *this)

{
  int iVar1;
  undefined4 uVar2;
  char *pcVar3;
  
  iVar1 = req(this,*(undefined4 *)(this + 0xc),3,"/tmp/jiritsu/libJit.so","/tmp/jiritsu/tmmc.jit",0)
  ;
  if (iVar1 == 0) {
    iVar1 = 0x1f;
    while (*(int *)(this + 8) != 10) {
      iVar1 = iVar1 + -1;
      if (iVar1 == 0) {
        pcVar3 = "IMJ_REQ_EXIT load failed";
        goto LAB_0010d32c;
      }
      usleep(100000);
    }
    jiritsu_cpp_logrec(0x84,"IMJ_REQ_EXIT issued");
    uVar2 = *(undefined4 *)(this + 8);
  }
  else {
    pcVar3 = "IMJ_REQ_EXIT req failed";
LAB_0010d32c:
    jiritsu_cpp_logrec(0x81,pcVar3);
    uVar2 = 0x1e;
    *(undefined4 *)(this + 8) = 0x1e;
  }
  return uVar2;
}



--- INSTRUCTIONS / REFERENCES ---
STRING REF: 001139a6 | /tmp/jiritsu/tmmc.jit
  FROM: 0010d2fc
DATA/GLOBAL REF: 001139a6 | s_/tmp/jiritsu/tmmc.jit_001139a6 | add x4,x4,#0x9a6
  FROM: 0010d2fc
STRING REF: 001139d2 | /tmp/jiritsu/libJit.so
  FROM: 0010d308
DATA/GLOBAL REF: 001139d2 | s_/tmp/jiritsu/libJit.so_001139d2 | add x3,x3,#0x9d2
  FROM: 0010d308
CALL: stop [0010d2e8] -> req [00106b50]
  SITE: 0010d31c
DATA/GLOBAL REF: 0010d34c | LAB_0010d34c | cbz w0,0x0010d34c
  FROM: 0010d320
STRING REF: 00136ed1 | IMJ_REQ_EXIT req failed
  FROM: 0010d328
DATA/GLOBAL REF: 00136ed1 | s_IMJ_REQ_EXIT_req_failed_00136ed1 | add x1,x1,#0xed1
  FROM: 0010d328
CALL: stop [0010d2e8] -> jiritsu_cpp_logrec [00106750]
  SITE: 0010d330
DATA/GLOBAL REF: 0010d384 | LAB_0010d384 | b.eq 0x0010d384
  FROM: 0010d360
DATA/GLOBAL REF: 0010d378 | LAB_0010d378 | b.eq 0x0010d378
  FROM: 0010d368
CALL: stop [0010d2e8] -> usleep [00106b40]
  SITE: 0010d370
DATA/GLOBAL REF: 0010d358 | LAB_0010d358 | b 0x0010d358
  FROM: 0010d374
STRING REF: 00136ee9 | IMJ_REQ_EXIT load failed
  FROM: 0010d37c
DATA/GLOBAL REF: 00136ee9 | s_IMJ_REQ_EXIT_load_failed_00136ee9 | add x1,x1,#0xee9
  FROM: 0010d37c
DATA/GLOBAL REF: 0010d32c | LAB_0010d32c | b 0x0010d32c
  FROM: 0010d380
STRING REF: 00136f02 | IMJ_REQ_EXIT issued
  FROM: 0010d38c
DATA/GLOBAL REF: 00136f02 | s_IMJ_REQ_EXIT_issued_00136f02 | add x1,x1,#0xf02
  FROM: 0010d38c
DATA/GLOBAL REF: 0010d33c | LAB_0010d33c | b 0x0010d33c
  FROM: 0010d398


##################################################
FUNCTION ANALYSIS
NAME: unlink
ENTRY: EXTERNAL:00000023
DEPTH: 2
THUNK: false
EXTERNAL: true
BODY: [empty]

##################################################

--- DECOMPILED SOURCE ---
DECOMPILER ERROR: Exception while decompiling EXTERNAL:00000023: Cannot marshal address space: EXTERNAL


--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: unlink
ENTRY: 0014c1f8
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[0014c1f8, 0014c1f8]]
##################################################
THUNK TARGET: unlink [EXTERNAL:00000023]

--- DECOMPILED SOURCE ---

/* WARNING: Control flow encountered bad instruction data */
/* WARNING: Unknown calling convention -- yet parameter storage is locked */

int unlink(char *__name)

{
                    /* WARNING: Bad instruction - Truncating control flow here */
  halt_baddata();
}



--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: __errno_location
ENTRY: EXTERNAL:0000003a
DEPTH: 2
THUNK: false
EXTERNAL: true
BODY: [empty]

##################################################

--- DECOMPILED SOURCE ---
DECOMPILER ERROR: Exception while decompiling EXTERNAL:0000003a: Cannot marshal address space: EXTERNAL


--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: __errno_location
ENTRY: 0014c300
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[0014c300, 0014c300]]
##################################################
THUNK TARGET: __errno_location [EXTERNAL:0000003a]

--- DECOMPILED SOURCE ---

/* WARNING: Control flow encountered bad instruction data */
/* WARNING: Unknown calling convention -- yet parameter storage is locked */

int * __errno_location(void)

{
                    /* WARNING: Bad instruction - Truncating control flow here */
  halt_baddata();
}



--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: open
ENTRY: EXTERNAL:0000000c
DEPTH: 2
THUNK: false
EXTERNAL: true
BODY: [empty]

##################################################

--- DECOMPILED SOURCE ---
DECOMPILER ERROR: Exception while decompiling EXTERNAL:0000000c: Cannot marshal address space: EXTERNAL


--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: open
ENTRY: 0014c0c0
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[0014c0c0, 0014c0c0]]
##################################################
THUNK TARGET: open [EXTERNAL:0000000c]

--- DECOMPILED SOURCE ---

/* WARNING: Control flow encountered bad instruction data */
/* WARNING: Unknown calling convention -- yet parameter storage is locked */

int open(char *__file,int __oflag,...)

{
                    /* WARNING: Bad instruction - Truncating control flow here */
  halt_baddata();
}



--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: close
ENTRY: EXTERNAL:00000041
DEPTH: 2
THUNK: false
EXTERNAL: true
BODY: [empty]

##################################################

--- DECOMPILED SOURCE ---
DECOMPILER ERROR: Exception while decompiling EXTERNAL:00000041: Cannot marshal address space: EXTERNAL


--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: close
ENTRY: 0014c348
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[0014c348, 0014c348]]
##################################################
THUNK TARGET: close [EXTERNAL:00000041]

--- DECOMPILED SOURCE ---

/* WARNING: Control flow encountered bad instruction data */
/* WARNING: Unknown calling convention -- yet parameter storage is locked */

int close(int __fd)

{
                    /* WARNING: Bad instruction - Truncating control flow here */
  halt_baddata();
}



--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: fdopendir
ENTRY: EXTERNAL:0000002d
DEPTH: 2
THUNK: false
EXTERNAL: true
BODY: [empty]

##################################################

--- DECOMPILED SOURCE ---
DECOMPILER ERROR: Exception while decompiling EXTERNAL:0000002d: Cannot marshal address space: EXTERNAL


--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: fdopendir
ENTRY: 0014c268
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[0014c268, 0014c268]]
##################################################
THUNK TARGET: fdopendir [EXTERNAL:0000002d]

--- DECOMPILED SOURCE ---

/* WARNING: Control flow encountered bad instruction data */
/* WARNING: Unknown calling convention -- yet parameter storage is locked */

DIR * fdopendir(int __fd)

{
                    /* WARNING: Bad instruction - Truncating control flow here */
  halt_baddata();
}



--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: readdir
ENTRY: EXTERNAL:0000002a
DEPTH: 2
THUNK: false
EXTERNAL: true
BODY: [empty]

##################################################

--- DECOMPILED SOURCE ---
DECOMPILER ERROR: Exception while decompiling EXTERNAL:0000002a: Cannot marshal address space: EXTERNAL


--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: readdir
ENTRY: 0014c248
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[0014c248, 0014c248]]
##################################################
THUNK TARGET: readdir [EXTERNAL:0000002a]

--- DECOMPILED SOURCE ---

/* WARNING: Control flow encountered bad instruction data */
/* WARNING: Unknown calling convention -- yet parameter storage is locked */

dirent * readdir(DIR *__dirp)

{
                    /* WARNING: Bad instruction - Truncating control flow here */
  halt_baddata();
}



--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: strlen
ENTRY: EXTERNAL:00000006
DEPTH: 2
THUNK: false
EXTERNAL: true
BODY: [empty]

##################################################

--- DECOMPILED SOURCE ---
DECOMPILER ERROR: Exception while decompiling EXTERNAL:00000006: Cannot marshal address space: EXTERNAL


--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: strlen
ENTRY: 0014c078
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[0014c078, 0014c078]]
##################################################
THUNK TARGET: strlen [EXTERNAL:00000006]

--- DECOMPILED SOURCE ---

/* WARNING: Control flow encountered bad instruction data */
/* WARNING: Unknown calling convention -- yet parameter storage is locked */

size_t strlen(char *__s)

{
                    /* WARNING: Bad instruction - Truncating control flow here */
  halt_baddata();
}



--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: jiritsu_cppdump_logrec
ENTRY: 00107298
DEPTH: 2
THUNK: false
EXTERNAL: false
BODY: [[00107298, 001072f7]]
##################################################

--- DECOMPILED SOURCE ---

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



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0014c0c8 | __stack_chk_guard | ldr x4,[x19]
  FROM: 001072b4
CALL: jiritsu_cppdump_logrec [00107298] -> jiritsu_logrec [00107030]
  SITE: 001072d0
DATA/GLOBAL REF: 001072ec | LAB_001072ec | b.eq 0x001072ec
  FROM: 001072e4
CALL: jiritsu_cppdump_logrec [00107298] -> __stack_chk_fail [00106260]
  SITE: 001072e8


##################################################
FUNCTION ANALYSIS
NAME: closedir
ENTRY: EXTERNAL:00000020
DEPTH: 2
THUNK: false
EXTERNAL: true
BODY: [empty]

##################################################

--- DECOMPILED SOURCE ---
DECOMPILER ERROR: Exception while decompiling EXTERNAL:00000020: Cannot marshal address space: EXTERNAL


--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: closedir
ENTRY: 0014c1d0
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[0014c1d0, 0014c1d0]]
##################################################
THUNK TARGET: closedir [EXTERNAL:00000020]

--- DECOMPILED SOURCE ---

/* WARNING: Control flow encountered bad instruction data */
/* WARNING: Unknown calling convention -- yet parameter storage is locked */

int closedir(DIR *__dirp)

{
                    /* WARNING: Bad instruction - Truncating control flow here */
  halt_baddata();
}



--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: init
ENTRY: 0010c4c4
DEPTH: 2
THUNK: false
EXTERNAL: false
BODY: [[0010c4c4, 0010c603]]
##################################################

--- DECOMPILED SOURCE ---

/* IM_JIRITSU::CImJiritsu::init() */

void __thiscall IM_JIRITSU::CImJiritsu::init(CImJiritsu *this)

{
  uint uVar1;
  int iVar2;
  char *pcVar3;
  char *local_30;
  undefined4 local_28;
  undefined *local_20;
  ulong local_18;
  undefined2 local_10;
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  uVar1 = osal_dynamic_id(0x2a,0x16f,this + 0xc);
  if (uVar1 == 0) {
    local_30 = "jiritsu";
    local_10 = 0x16f;
    local_28 = 0;
    local_18 = (ulong)*(uint *)(this + 0xc);
    local_20 = PTR_jiritsu_thread_0014af88;
    FUN_0010c2a4(0,"[JIT] jiritsu_thread create B. ");
    uVar1 = osal_create_waitable_thread(&local_30,this + 0x10);
    if ((int)uVar1 < 0) {
      pcVar3 = "create thread failed: %d";
      goto LAB_0010c508;
    }
    FUN_0010c2a4(1,"[JIT] jiritsu_thread create E. ");
    iVar2 = req(this,*(undefined4 *)(this + 0xc),1,"/tmp/jiritsu/libJit.so","/tmp/jiritsu/tmmc.jit",
                "MAIN()");
    if (iVar2 == 0) {
      jiritsu_cpp_logrec(0x84,"IMJ_REQ_LOAD issued");
      goto LAB_0010c518;
    }
    jiritsu_cpp_logrec(0x81,"IMJ_REQ_LOAD failed");
  }
  else {
    pcVar3 = "alloc qid failed(%d)";
LAB_0010c508:
    jiritsu_cpp_logrec(0x81,pcVar3,uVar1);
  }
  *(undefined4 *)(this + 8) = 1;
LAB_0010c518:
  if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(PTR___stack_chk_guard_0014af90,
                     local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
  }
  return;
}



--- INSTRUCTIONS / REFERENCES ---
CALL: init [0010c4c4] -> osal_dynamic_id [001069c0]
  SITE: 0010c4f4
DATA/GLOBAL REF: 0010c534 | LAB_0010c534 | cbz w0,0x0010c534
  FROM: 0010c4f8
STRING REF: 00136701 | alloc qid failed(%d)
  FROM: 0010c504
DATA/GLOBAL REF: 00136701 | s_alloc_qid_failed(%d)_00136701 | add x1,x1,#0x701
  FROM: 0010c504
CALL: init [0010c4c4] -> jiritsu_cpp_logrec [00106150]
  SITE: 0010c50c
DATA/GLOBAL REF: 0014c0c8 | __stack_chk_guard | ldr x0,[x20, #0xf90]
  FROM: 0010c518
DATA/GLOBAL REF: 0010c5f8 | LAB_0010c5f8 | b.eq 0x0010c5f8
  FROM: 0010c52c
CALL: init [0010c4c4] -> __stack_chk_fail [00106260]
  SITE: 0010c530
STRING REF: 0011348a | jiritsu
  FROM: 0010c53c
DATA/GLOBAL REF: 0011348a | s_jiritsu_0011348a | str x1,[sp, #0x20]
  FROM: 0010c53c
DATA/GLOBAL REF: 0014af88 | PTR_jiritsu_thread_0014af88 | ldr x1,[x1, #0xf88]
  FROM: 0010c54c
DATA/GLOBAL REF: 001077ec | jiritsu_thread | str x1,[sp, #0x30]
  FROM: 0010c558
STRING REF: 00136716 | [JIT] jiritsu_thread create B. 
  FROM: 0010c560
DATA/GLOBAL REF: 00136716 | s_[JIT]_jiritsu_thread_create_B._00136716 | add x1,x1,#0x716
  FROM: 0010c560
CALL: init [0010c4c4] -> FUN_0010c2a4 [0010c2a4]
  SITE: 0010c56c
CALL: init [0010c4c4] -> osal_create_waitable_thread [00106230]
  SITE: 0010c578
DATA/GLOBAL REF: 0010c590 | LAB_0010c590 | tbz w0,#0x1f,0x0010c590
  FROM: 0010c580
STRING REF: 00136736 | create thread failed: %d
  FROM: 0010c588
DATA/GLOBAL REF: 00136736 | s_create_thread_failed:_%d_00136736 | add x1,x1,#0x736
  FROM: 0010c588
DATA/GLOBAL REF: 0010c508 | LAB_0010c508 | b 0x0010c508
  FROM: 0010c58c
STRING REF: 0013674f | [JIT] jiritsu_thread create E. 
  FROM: 0010c598
DATA/GLOBAL REF: 0013674f | s_[JIT]_jiritsu_thread_create_E._0013674f | add x1,x1,#0x74f
  FROM: 0010c598
STRING REF: 0013676f | MAIN()
  FROM: 0010c5b0
DATA/GLOBAL REF: 0013676f | s_MAIN()_0013676f | add x5,x5,#0x76f
  FROM: 0010c5b0
CALL: init [0010c4c4] -> req [00106b50]
  SITE: 0010c5c8
DATA/GLOBAL REF: 0010c5e4 | LAB_0010c5e4 | cbz w0,0x0010c5e4
  FROM: 0010c5cc
STRING REF: 00136776 | IMJ_REQ_LOAD failed
  FROM: 0010c5d8
DATA/GLOBAL REF: 00136776 | s_IMJ_REQ_LOAD_failed_00136776 | add x1,x1,#0x776
  FROM: 0010c5d8
CALL: init [0010c4c4] -> jiritsu_cpp_logrec [00106750]
  SITE: 0010c5dc
DATA/GLOBAL REF: 0010c510 | LAB_0010c510 | b 0x0010c510
  FROM: 0010c5e0
STRING REF: 0013678a | IMJ_REQ_LOAD issued
  FROM: 0010c5ec
DATA/GLOBAL REF: 0013678a | s_IMJ_REQ_LOAD_issued_0013678a | add x1,x1,#0x78a
  FROM: 0010c5ec
DATA/GLOBAL REF: 0010c518 | LAB_0010c518 | b 0x0010c518
  FROM: 0010c5f4


##################################################
FUNCTION ANALYSIS
NAME: usleep
ENTRY: EXTERNAL:00000036
DEPTH: 2
THUNK: false
EXTERNAL: true
BODY: [empty]

##################################################

--- DECOMPILED SOURCE ---
DECOMPILER ERROR: Exception while decompiling EXTERNAL:00000036: Cannot marshal address space: EXTERNAL


--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: usleep
ENTRY: 0014c2d8
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[0014c2d8, 0014c2d8]]
##################################################
THUNK TARGET: usleep [EXTERNAL:00000036]

--- DECOMPILED SOURCE ---

/* WARNING: Control flow encountered bad instruction data */
/* WARNING: Unknown calling convention -- yet parameter storage is locked */

int usleep(__useconds_t __useconds)

{
                    /* WARNING: Bad instruction - Truncating control flow here */
  halt_baddata();
}



--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: run
ENTRY: 0010d1c8
DEPTH: 2
THUNK: false
EXTERNAL: false
BODY: [[0010d1c8, 0010d2e7]]
##################################################

--- DECOMPILED SOURCE ---

/* IM_JIRITSU::CImJiritsu::run(char const*) */

undefined4 __thiscall IM_JIRITSU::CImJiritsu::run(CImJiritsu *this,char *param_1)

{
  uchar uVar1;
  int iVar2;
  undefined4 uVar3;
  char *pcVar4;
  
  if (*(int *)(this + 8) - 0x19U < 2) {
    pcVar4 = "IMJ_REQ_RUN busy";
LAB_0010d1f8:
    uVar1 = 0x84;
LAB_0010d1fc:
    jiritsu_cpp_logrec(uVar1,pcVar4);
    uVar3 = *(undefined4 *)(this + 8);
  }
  else {
    if (param_1 == (char *)0x0) {
      param_1 = "MAIN()";
    }
    iVar2 = req(this,*(undefined4 *)(this + 0xc),1,"/tmp/jiritsu/libJit.so","/tmp/jiritsu/tmmc.jit",
                param_1);
    if (iVar2 == 0) {
      iVar2 = 0x1f;
      while (*(int *)(this + 8) != 0xe) {
        iVar2 = iVar2 + -1;
        if (iVar2 == 0) {
          uVar1 = 0x81;
          pcVar4 = "IMJ_REQ_LOAD load failed";
          goto LAB_0010d1fc;
        }
        usleep(100000);
      }
      iVar2 = req(this,*(undefined4 *)(this + 0xc),2,"/tmp/jiritsu/libJit.so",
                  "/tmp/jiritsu/tmmc.jit",param_1);
      if (iVar2 == 0) {
        pcVar4 = "IMJ_REQ_RUN issued";
        goto LAB_0010d1f8;
      }
      pcVar4 = "IMJ_REQ_RUN failed";
    }
    else {
      pcVar4 = "IMJ_REQ_LOAD req failed";
    }
    jiritsu_cpp_logrec(0x81,pcVar4);
    uVar3 = 0x18;
    *(undefined4 *)(this + 8) = 0x18;
  }
  return uVar3;
}



--- INSTRUCTIONS / REFERENCES ---
DATA/GLOBAL REF: 0010d208 | LAB_0010d208 | b.hi 0x0010d208
  FROM: 0010d1ec
STRING REF: 00136e69 | IMJ_REQ_RUN busy
  FROM: 0010d1f4
DATA/GLOBAL REF: 00136e69 | s_IMJ_REQ_RUN_busy_00136e69 | add x1,x1,#0xe69
  FROM: 0010d1f4
CALL: run [0010d1c8] -> jiritsu_cpp_logrec [00106750]
  SITE: 0010d1fc
DATA/GLOBAL REF: 0010d25c | LAB_0010d25c | b 0x0010d25c
  FROM: 0010d204
DATA/GLOBAL REF: 0010d218 | LAB_0010d218 | cbnz x1,0x0010d218
  FROM: 0010d20c
DATA/GLOBAL REF: 0013676f | s_MAIN()_0013676f | mov x5,x20
  FROM: 0010d224
DATA/GLOBAL REF: 001139a6 | s_/tmp/jiritsu/tmmc.jit_001139a6 | add x4,x22,#0x9a6
  FROM: 0010d228
DATA/GLOBAL REF: 001139d2 | s_/tmp/jiritsu/libJit.so_001139d2 | add x3,x21,#0x9d2
  FROM: 0010d22c
CALL: run [0010d1c8] -> req [00106b50]
  SITE: 0010d23c
DATA/GLOBAL REF: 0010d270 | LAB_0010d270 | cbz w0,0x0010d270
  FROM: 0010d240
STRING REF: 00136e7a | IMJ_REQ_LOAD req failed
  FROM: 0010d248
DATA/GLOBAL REF: 00136e7a | s_IMJ_REQ_LOAD_req_failed_00136e7a | add x1,x1,#0xe7a
  FROM: 0010d248
DATA/GLOBAL REF: 0010d2b8 | LAB_0010d2b8 | b.eq 0x0010d2b8
  FROM: 0010d284
DATA/GLOBAL REF: 0010d2a8 | LAB_0010d2a8 | b.eq 0x0010d2a8
  FROM: 0010d28c
CALL: run [0010d1c8] -> usleep [00106b40]
  SITE: 0010d294
DATA/GLOBAL REF: 0010d27c | LAB_0010d27c | b 0x0010d27c
  FROM: 0010d298
STRING REF: 00136ea5 | IMJ_REQ_RUN issued
  FROM: 0010d2a0
DATA/GLOBAL REF: 00136ea5 | s_IMJ_REQ_RUN_issued_00136ea5 | add x1,x1,#0xea5
  FROM: 0010d2a0
DATA/GLOBAL REF: 0010d1f8 | LAB_0010d1f8 | b 0x0010d1f8
  FROM: 0010d2a4
STRING REF: 00136eb8 | IMJ_REQ_LOAD load failed
  FROM: 0010d2b0
DATA/GLOBAL REF: 00136eb8 | s_IMJ_REQ_LOAD_load_failed_00136eb8 | add x1,x1,#0xeb8
  FROM: 0010d2b0
DATA/GLOBAL REF: 0010d1fc | LAB_0010d1fc | b 0x0010d1fc
  FROM: 0010d2b4
DATA/GLOBAL REF: 0010d29c | LAB_0010d29c | cbz w0,0x0010d29c
  FROM: 0010d2d8
STRING REF: 00136e92 | IMJ_REQ_RUN failed
  FROM: 0010d2e0
DATA/GLOBAL REF: 00136e92 | s_IMJ_REQ_RUN_failed_00136e92 | add x1,x1,#0xe92
  FROM: 0010d2e0
DATA/GLOBAL REF: 0010d24c | LAB_0010d24c | b 0x0010d24c
  FROM: 0010d2e4


##################################################
FUNCTION ANALYSIS
NAME: sys_set_timeofday
ENTRY: 001084ec
DEPTH: 2
THUNK: false
EXTERNAL: false
BODY: [[001084ec, 001085e7]]
##################################################

--- DECOMPILED SOURCE ---

undefined4
sys_set_timeofday(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4,
                 undefined4 param_5,undefined4 param_6)

{
  uint uVar1;
  undefined4 uVar2;
  char local_208 [512];
  long local_8;
  
  local_8 = *(long *)PTR___stack_chk_guard_0014af90;
  local_208[0] = '\0';
  local_208[1] = '\0';
  local_208[2] = '\0';
  local_208[3] = '\0';
  local_208[4] = '\0';
  local_208[5] = '\0';
  local_208[6] = '\0';
  local_208[7] = '\0';
  local_208[8] = '\0';
  local_208[9] = '\0';
  local_208[10] = '\0';
  local_208[0xb] = '\0';
  local_208[0xc] = '\0';
  local_208[0xd] = '\0';
  local_208[0xe] = '\0';
  local_208[0xf] = '\0';
  memset(local_208 + 0x10,0,0x1f0);
  __snprintf_chk(local_208,0x200,1,0x200,"/bin/date -s %02d%02d%02d%02d%04d.%02d",param_2,param_3,
                 param_4,param_5,param_1,param_6);
  uVar1 = CShellExecute::ExecShellNew(local_208);
  uVar2 = 0;
  if (uVar1 != 0) {
    uVar2 = 0x10000023;
    jiritsu_cpp_logrec(0x81,"ExecShell err(NULL) ret = 0x%x",uVar1);
  }
  sync();
  if (local_8 - *(long *)PTR___stack_chk_guard_0014af90 != 0) {
                    /* WARNING: Subroutine does not return */
    __stack_chk_fail(local_8 - *(long *)PTR___stack_chk_guard_0014af90,0);
  }
  return uVar2;
}



--- INSTRUCTIONS / REFERENCES ---
CALL: sys_set_timeofday [001084ec] -> memset [00106460]
  SITE: 00108544
STRING REF: 00113442 | /bin/date -s %02d%02d%02d%02d%04d.%02d
  FROM: 00108560
DATA/GLOBAL REF: 00113442 | s_/bin/date_-s_%02d%02d%02d%02d%04_00113442 | add x4,x4,#0x442
  FROM: 00108560
CALL: sys_set_timeofday [001084ec] -> __snprintf_chk [00106530]
  SITE: 00108578
CALL: sys_set_timeofday [001084ec] -> ExecShellNew [00106f10]
  SITE: 00108580
DATA/GLOBAL REF: 001085a8 | LAB_001085a8 | cbz w0,0x001085a8
  FROM: 00108588
STRING REF: 00113423 | ExecShell err(NULL) ret = 0x%x
  FROM: 001085a0
DATA/GLOBAL REF: 00113423 | s_ExecShell_err(NULL)_ret_=_0x%x_00113423 | add x1,x1,#0x423
  FROM: 001085a0
CALL: sys_set_timeofday [001084ec] -> jiritsu_cpp_logrec [00106150]
  SITE: 001085a4
CALL: sys_set_timeofday [001084ec] -> sync [001063c0]
  SITE: 001085a8
DATA/GLOBAL REF: 001085c8 | LAB_001085c8 | b.eq 0x001085c8
  FROM: 001085c0
CALL: sys_set_timeofday [001084ec] -> __stack_chk_fail [00106260]
  SITE: 001085c4


##################################################
FUNCTION ANALYSIS
NAME: osal_wai_sem_tmo
ENTRY: EXTERNAL:00000055
DEPTH: 2
THUNK: false
EXTERNAL: true
BODY: [empty]

##################################################

--- DECOMPILED SOURCE ---
DECOMPILER ERROR: Exception while decompiling EXTERNAL:00000055: Cannot marshal address space: EXTERNAL


--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: osal_wai_sem_tmo
ENTRY: 0014c028
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[0014c028, 0014c028]]
##################################################
THUNK TARGET: osal_wai_sem_tmo [EXTERNAL:00000055]

--- DECOMPILED SOURCE ---

/* WARNING: Control flow encountered bad instruction data */

void osal_wai_sem_tmo(void)

{
                    /* WARNING: Bad instruction - Truncating control flow here */
  halt_baddata();
}



--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: osal_sig_sem
ENTRY: EXTERNAL:00000082
DEPTH: 2
THUNK: false
EXTERNAL: true
BODY: [empty]

##################################################

--- DECOMPILED SOURCE ---
DECOMPILER ERROR: Exception while decompiling EXTERNAL:00000082: Cannot marshal address space: EXTERNAL


--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: osal_sig_sem
ENTRY: 0014c428
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[0014c428, 0014c428]]
##################################################
THUNK TARGET: osal_sig_sem [EXTERNAL:00000082]

--- DECOMPILED SOURCE ---

/* WARNING: Control flow encountered bad instruction data */

void osal_sig_sem(void)

{
                    /* WARNING: Bad instruction - Truncating control flow here */
  halt_baddata();
}



--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: memcpy
ENTRY: EXTERNAL:00000003
DEPTH: 2
THUNK: false
EXTERNAL: true
BODY: [empty]

##################################################

--- DECOMPILED SOURCE ---
DECOMPILER ERROR: Exception while decompiling EXTERNAL:00000003: Cannot marshal address space: EXTERNAL


--- INSTRUCTIONS / REFERENCES ---


##################################################
FUNCTION ANALYSIS
NAME: memcpy
ENTRY: 0014c018
DEPTH: 2
THUNK: true
EXTERNAL: false
BODY: [[0014c018, 0014c018]]
##################################################
THUNK TARGET: memcpy [EXTERNAL:00000003]

--- DECOMPILED SOURCE ---

/* WARNING: Control flow encountered bad instruction data */
/* WARNING: Unknown calling convention -- yet parameter storage is locked */

void * memcpy(void *__dest,void *__src,size_t __n)

{
                    /* WARNING: Bad instruction - Truncating control flow here */
  halt_baddata();
}



--- INSTRUCTIONS / REFERENCES ---



##################################################
FINAL SUMMARY
##################################################
DISCOVERED FUNCTIONS: 89
PROCESSED FUNCTIONS: 89
UNIQUE CALL RELATIONS: 162
UNIQUE STRING REFERENCES: 74
UNIQUE DATA/GLOBAL REFERENCES: 363

--- FUNCTION ADDRESS MAP ---
00108610 | DEPTH=0 | cmd_mode
0010adb8 | DEPTH=0 | cmd_mount
00108860 | DEPTH=0 | cmd_format
00108b90 | DEPTH=0 | cmd_start
00108e60 | DEPTH=0 | cmd_debug
00109400 | DEPTH=0 | cmd_factory
00106460 | DEPTH=1 | memset
00106260 | DEPTH=1 | __stack_chk_fail
00106170 | DEPTH=1 | sys_file_chk_exist
00106100 | DEPTH=1 | mode_file_read
00106900 | DEPTH=1 | sys_file_remove
00106650 | DEPTH=1 | strcpy
00106530 | DEPTH=1 | __snprintf_chk
001061b0 | DEPTH=1 | mode_file_write
00106130 | DEPTH=1 | sys_mount
00106700 | DEPTH=1 | sys_dir_create
00107000 | DEPTH=1 | sys_umount
00106370 | DEPTH=1 | sys_media_mount
00113148 | DEPTH=1 | FUN_00113148
00106750 | DEPTH=1 | jiritsu_cpp_logrec
00106710 | DEPTH=1 | sys_rm_tree
00106150 | DEPTH=1 | jiritsu_cpp_logrec
00106560 | DEPTH=1 | stop
00106780 | DEPTH=1 | unlink
00106bb0 | DEPTH=1 | __errno_location
001062e0 | DEPTH=1 | open
00106ca0 | DEPTH=1 | close
00106940 | DEPTH=1 | fdopendir
001068e0 | DEPTH=1 | readdir
00106220 | DEPTH=1 | strlen
00106a20 | DEPTH=1 | jiritsu_cppdump_logrec
001066c0 | DEPTH=1 | closedir
00106d30 | DEPTH=1 | init
00106b40 | DEPTH=1 | usleep
00106660 | DEPTH=1 | run
00106820 | DEPTH=1 | sys_set_timeofday
00106110 | DEPTH=1 | osal_wai_sem_tmo
00106fb0 | DEPTH=1 | osal_sig_sem
00106080 | DEPTH=1 | memcpy
EXTERNAL:00000014 | DEPTH=2 | memset
0014c138 | DEPTH=2 | memset
EXTERNAL:00000008 | DEPTH=2 | __stack_chk_fail
0014c090 | DEPTH=2 | __stack_chk_fail
00108224 | DEPTH=2 | sys_file_chk_exist
00108178 | DEPTH=2 | mode_file_read
00108350 | DEPTH=2 | sys_file_remove
EXTERNAL:0000001d | DEPTH=2 | strcpy
0014c1a8 | DEPTH=2 | strcpy
EXTERNAL:0000001a | DEPTH=2 | __snprintf_chk
0014c180 | DEPTH=2 | __snprintf_chk
001080b8 | DEPTH=2 | mode_file_write
00108040 | DEPTH=2 | sys_mount
00107908 | DEPTH=2 | sys_dir_create
0010fc40 | DEPTH=2 | umount
00108058 | DEPTH=2 | sys_umount
0010abe0 | DEPTH=2 | sys_media_mount
00106d00 | DEPTH=2 | __xstat
001072f8 | DEPTH=2 | jiritsu_cpp_logrec
00107b10 | DEPTH=2 | sys_rm_tree
00107360 | DEPTH=2 | jiritsu_cpp_logrec
0010d2e8 | DEPTH=2 | stop
EXTERNAL:00000023 | DEPTH=2 | unlink
0014c1f8 | DEPTH=2 | unlink
EXTERNAL:0000003a | DEPTH=2 | __errno_location
0014c300 | DEPTH=2 | __errno_location
EXTERNAL:0000000c | DEPTH=2 | open
0014c0c0 | DEPTH=2 | open
EXTERNAL:00000041 | DEPTH=2 | close
0014c348 | DEPTH=2 | close
EXTERNAL:0000002d | DEPTH=2 | fdopendir
0014c268 | DEPTH=2 | fdopendir
EXTERNAL:0000002a | DEPTH=2 | readdir
0014c248 | DEPTH=2 | readdir
EXTERNAL:00000006 | DEPTH=2 | strlen
0014c078 | DEPTH=2 | strlen
00107298 | DEPTH=2 | jiritsu_cppdump_logrec
EXTERNAL:00000020 | DEPTH=2 | closedir
0014c1d0 | DEPTH=2 | closedir
0010c4c4 | DEPTH=2 | init
EXTERNAL:00000036 | DEPTH=2 | usleep
0014c2d8 | DEPTH=2 | usleep
0010d1c8 | DEPTH=2 | run
001084ec | DEPTH=2 | sys_set_timeofday
EXTERNAL:00000055 | DEPTH=2 | osal_wai_sem_tmo
0014c028 | DEPTH=2 | osal_wai_sem_tmo
EXTERNAL:00000082 | DEPTH=2 | osal_sig_sem
0014c428 | DEPTH=2 | osal_sig_sem
EXTERNAL:00000003 | DEPTH=2 | memcpy
0014c018 | DEPTH=2 | memcpy

--- ALL STRINGS ---
00113197 | /tmp/jmode
001134af | /dev/nflasha6
00113492 | cmd_format: folder name
001134d5 | cmd_format: sys_rm_tree err=%d
001134bd | cmd_format: thread stop
001134f4 | /tmp/jbusy
001134ff | cmd_format: delete jbusy=%d
0011351b | [cmd_format] delete jbusy error. (%d)
00113541 | cmd_format: opendir
00113555 | cmd_format: exist
00113567 | cmd_format: exist: %s
0011357d | [ERROR] JBUSY exists check error. (errno=%d)
001135aa | cmd_start: jmode err not Manual
001135ca | cmd_start: g_pImJInst is NULL
00113719 | cmd_start: Thred create fail
001135e8 | cmd_start: DIR_MOUNT_FAIL
00113602 | cmd_start: DIR_NOTHING
00113619 | cmd_start: JMODE_OPEN_FAIL
00113634 | cmd_start: SCR_CREATE_FAIL
0011364f | cmd_start: SCR_LOAD_FAIL
00113668 | cmd_start: SO_OPEN_FAIL
00113680 | cmd_start: SYM_LOAD_FAIL
00113699 | cmd_start: SYM_SCR_FAIL
001136b1 | cmd_start: RUN_FAIL
001136c5 | cmd_start: RUN_START
001136da | cmd_start: RUN_BUSY
001136ee | cmd_start: SYM_RUN_FAIL
00113706 | cmd_start: status 
0011389f | cmd_factory: access size over
001138bd | cmd_factory: data not enogth
001138da | cmd_factory: wai_sem
001138ef | cmd_factory: sig_sem
0011336a | sys_file_chk_exist: stat errno = %d
0011338e | sys_file_chk_exist: stat file
0011332e | mode_file_read: open err file_path
00113351 | mode_file_read: read err
001133cb | sys_file_remove:
001133dc | remove err file
001132ef | mode_file_write: open err file_path
00113313 | mode_file_write: write err
00113211 | sys_dir_create:
00113221 | mkdir err dir
001372c8 | mountInfoLoad error.
001372dd | [Fsys]Fsys_Unmount error.
001372f7 | mountInfoDelete error.
0013730e | [POSIX]umount error.
0011322f | sys_rm_tree: path
0011326f | %s/%s
00113241 | sys_rm_tree: opendir
00113256 | sys_rm_tree: opendir: %s
00113275 | sys_rm_tree: rmdir
00113288 | sys_rm_tree: rmdir: %s
0011329f | sys_rm_tree: unlink
001132b3 | sys_rm_tree: unlink: %s
001139a6 | /tmp/jiritsu/tmmc.jit
001139d2 | /tmp/jiritsu/libJit.so
00136ed1 | IMJ_REQ_EXIT req failed
00136ee9 | IMJ_REQ_EXIT load failed
00136f02 | IMJ_REQ_EXIT issued
00136701 | alloc qid failed(%d)
0011348a | jiritsu
00136716 | [JIT] jiritsu_thread create B. 
00136736 | create thread failed: %d
0013674f | [JIT] jiritsu_thread create E. 
0013676f | MAIN()
00136776 | IMJ_REQ_LOAD failed
0013678a | IMJ_REQ_LOAD issued
00136e69 | IMJ_REQ_RUN busy
00136e7a | IMJ_REQ_LOAD req failed
00136ea5 | IMJ_REQ_RUN issued
00136eb8 | IMJ_REQ_LOAD load failed
00136e92 | IMJ_REQ_RUN failed
00113442 | /bin/date -s %02d%02d%02d%02d%04d.%02d
00113423 | ExecShell err(NULL) ret = 0x%x

--- ALL CALL RELATIONS ---
cmd_mode [00108610] -> memset [00106460]
cmd_mode [00108610] -> __stack_chk_fail [00106260]
cmd_mode [00108610] -> sys_file_chk_exist [00106170]
cmd_mode [00108610] -> mode_file_read [00106100]
cmd_mode [00108610] -> sys_file_remove [00106900]
cmd_mode [00108610] -> strcpy [00106650]
cmd_mode [00108610] -> __snprintf_chk [00106530]
cmd_mode [00108610] -> mode_file_write [001061b0]
cmd_mount [0010adb8] -> sys_file_chk_exist [00106170]
cmd_mount [0010adb8] -> sys_mount [00106130]
cmd_mount [0010adb8] -> sys_dir_create [00106700]
cmd_mount [0010adb8] -> sys_umount [00107000]
cmd_mount [0010adb8] -> sys_file_remove [00106900]
cmd_mount [0010adb8] -> sys_media_mount [00106370]
cmd_format [00108860] -> FUN_00113148 [00113148]
cmd_format [00108860] -> jiritsu_cpp_logrec [00106750]
cmd_format [00108860] -> sys_rm_tree [00106710]
cmd_format [00108860] -> jiritsu_cpp_logrec [00106150]
cmd_format [00108860] -> __stack_chk_fail [00106260]
cmd_format [00108860] -> sys_mount [00106130]
cmd_format [00108860] -> stop [00106560]
cmd_format [00108860] -> unlink [00106780]
cmd_format [00108860] -> __errno_location [00106bb0]
cmd_format [00108860] -> open [001062e0]
cmd_format [00108860] -> close [00106ca0]
cmd_format [00108860] -> fdopendir [00106940]
cmd_format [00108860] -> readdir [001068e0]
cmd_format [00108860] -> strlen [00106220]
cmd_format [00108860] -> jiritsu_cppdump_logrec [00106a20]
cmd_format [00108860] -> closedir [001066c0]
cmd_start [00108b90] -> mode_file_read [00106100]
cmd_start [00108b90] -> jiritsu_cpp_logrec [00106750]
cmd_start [00108b90] -> __stack_chk_fail [00106260]
cmd_start [00108b90] -> init [00106d30]
cmd_start [00108b90] -> usleep [00106b40]
cmd_start [00108b90] -> jiritsu_cppdump_logrec [00106a20]
cmd_start [00108b90] -> run [00106660]
cmd_debug [00108e60] -> sys_set_timeofday [00106820]
cmd_factory [00109400] -> jiritsu_cpp_logrec [00106750]
cmd_factory [00109400] -> osal_wai_sem_tmo [00106110]
cmd_factory [00109400] -> osal_sig_sem [00106fb0]
cmd_factory [00109400] -> memcpy [00106080]
memset [00106460] -> memset [0014c138]
__stack_chk_fail [00106260] -> __stack_chk_fail [0014c090]
sys_file_chk_exist [00106170] -> sys_file_chk_exist [00108224]
mode_file_read [00106100] -> mode_file_read [00108178]
sys_file_remove [00106900] -> sys_file_remove [00108350]
strcpy [00106650] -> strcpy [0014c1a8]
__snprintf_chk [00106530] -> __snprintf_chk [0014c180]
mode_file_write [001061b0] -> mode_file_write [001080b8]
sys_mount [00106130] -> sys_mount [00108040]
sys_dir_create [00106700] -> sys_dir_create [00107908]
sys_umount [00107000] -> sys_umount [00108058]
sys_media_mount [00106370] -> sys_media_mount [0010abe0]
FUN_00113148 [00113148] -> __xstat [00106d00]
jiritsu_cpp_logrec [00106750] -> jiritsu_cpp_logrec [001072f8]
sys_rm_tree [00106710] -> sys_rm_tree [00107b10]
jiritsu_cpp_logrec [00106150] -> jiritsu_cpp_logrec [00107360]
stop [00106560] -> stop [0010d2e8]
unlink [00106780] -> unlink [0014c1f8]
__errno_location [00106bb0] -> __errno_location [0014c300]
open [001062e0] -> open [0014c0c0]
close [00106ca0] -> close [0014c348]
fdopendir [00106940] -> fdopendir [0014c268]
readdir [001068e0] -> readdir [0014c248]
strlen [00106220] -> strlen [0014c078]
jiritsu_cppdump_logrec [00106a20] -> jiritsu_cppdump_logrec [00107298]
closedir [001066c0] -> closedir [0014c1d0]
init [00106d30] -> init [0010c4c4]
usleep [00106b40] -> usleep [0014c2d8]
run [00106660] -> run [0010d1c8]
sys_set_timeofday [00106820] -> sys_set_timeofday [001084ec]
osal_wai_sem_tmo [00106110] -> osal_wai_sem_tmo [0014c028]
osal_sig_sem [00106fb0] -> osal_sig_sem [0014c428]
memcpy [00106080] -> memcpy [0014c018]
sys_file_chk_exist [00108224] -> __errno_location [00106bb0]
sys_file_chk_exist [00108224] -> stat [00106040]
sys_file_chk_exist [00108224] -> jiritsu_cpp_logrec [00106150]
sys_file_chk_exist [00108224] -> strlen [00106220]
sys_file_chk_exist [00108224] -> jiritsu_cppdump_logrec [00106a20]
sys_file_chk_exist [00108224] -> __stack_chk_fail [00106260]
mode_file_read [00108178] -> open [001062e0]
mode_file_read [00108178] -> strlen [00106220]
mode_file_read [00108178] -> jiritsu_cppdump_logrec [00106a20]
mode_file_read [00108178] -> memset [00106460]
mode_file_read [00108178] -> read [00106620]
mode_file_read [00108178] -> close [00106ca0]
mode_file_read [00108178] -> jiritsu_cpp_logrec [00106750]
sys_file_remove [00108350] -> sys_file_chk_exist [00106170]
sys_file_remove [00108350] -> remove [00106d20]
sys_file_remove [00108350] -> jiritsu_cpp_logrec [00106750]
sys_file_remove [00108350] -> strlen [00106220]
sys_file_remove [00108350] -> jiritsu_cppdump_logrec [00106a20]
mode_file_write [001080b8] -> open [001062e0]
mode_file_write [001080b8] -> strlen [00106220]
mode_file_write [001080b8] -> jiritsu_cppdump_logrec [00106a20]
mode_file_write [001080b8] -> write [00106d40]
mode_file_write [001080b8] -> fsync [00106970]
mode_file_write [001080b8] -> close [00106ca0]
mode_file_write [001080b8] -> sync [001063c0]
mode_file_write [001080b8] -> jiritsu_cpp_logrec [00106750]
sys_mount [00108040] -> mount [00106190]
sys_dir_create [00107908] -> mkdir [001065a0]
sys_dir_create [00107908] -> jiritsu_cpp_logrec [00106750]
sys_dir_create [00107908] -> strlen [00106220]
sys_dir_create [00107908] -> jiritsu_cppdump_logrec [00106a20]
umount [0010fc40] -> strncmp [001068b0]
umount [0010fc40] -> mountInfoLoad [00106a60]
umount [0010fc40] -> __cxa_allocate_exception [001063b0]
umount [0010fc40] -> runtime_error [00106f90]
umount [0010fc40] -> __cxa_throw [00106ed0]
umount [0010fc40] -> Fsys_Unmount [00106400]
umount [0010fc40] -> mountInfoDelete [00106e80]
umount [0010fc40] -> umount [00106cc0]
umount [0010fc40] -> __errno_location [00106bb0]
umount [0010fc40] -> __stack_chk_fail [00106260]
sys_media_mount [0010abe0] -> memset [00106460]
sys_media_mount [0010abe0] -> sys_media_status [00106240]
sys_media_mount [0010abe0] -> MountMedia [001067d0]
sys_media_mount [0010abe0] -> __snprintf_chk [00106530]
sys_media_mount [0010abe0] -> sys_selection_mount [00106300]
sys_media_mount [0010abe0] -> __stack_chk_fail [00106260]
sys_media_mount [0010abe0] -> sys_umount [00107000]
sys_media_mount [0010abe0] -> UnmountMedia [00106e50]
__xstat [00106d00] -> __xstat [0014c360]
jiritsu_cpp_logrec [001072f8] -> jiritsu_logrec [00107030]
jiritsu_cpp_logrec [001072f8] -> __stack_chk_fail [00106260]
sys_rm_tree [00107b10] -> jiritsu_cpp_logrec [00106750]
sys_rm_tree [00107b10] -> __stack_chk_fail [00106260]
sys_rm_tree [00107b10] -> opendir [001069b0]
sys_rm_tree [00107b10] -> readdir [001068e0]
sys_rm_tree [00107b10] -> strlen [00106220]
sys_rm_tree [00107b10] -> __snprintf_chk [00106530]
sys_rm_tree [00107b10] -> sys_rm_tree [00107b10]
sys_rm_tree [00107b10] -> closedir [001066c0]
sys_rm_tree [00107b10] -> __errno_location [00106bb0]
sys_rm_tree [00107b10] -> jiritsu_cppdump_logrec [00106a20]
sys_rm_tree [00107b10] -> rmdir [00107010]
sys_rm_tree [00107b10] -> unlink [00106780]
jiritsu_cpp_logrec [00107360] -> jiritsu_logrec [00107030]
jiritsu_cpp_logrec [00107360] -> __stack_chk_fail [00106260]
stop [0010d2e8] -> req [00106b50]
stop [0010d2e8] -> jiritsu_cpp_logrec [00106750]
stop [0010d2e8] -> usleep [00106b40]
jiritsu_cppdump_logrec [00107298] -> jiritsu_logrec [00107030]
jiritsu_cppdump_logrec [00107298] -> __stack_chk_fail [00106260]
init [0010c4c4] -> osal_dynamic_id [001069c0]
init [0010c4c4] -> jiritsu_cpp_logrec [00106150]
init [0010c4c4] -> __stack_chk_fail [00106260]
init [0010c4c4] -> FUN_0010c2a4 [0010c2a4]
init [0010c4c4] -> osal_create_waitable_thread [00106230]
init [0010c4c4] -> req [00106b50]
init [0010c4c4] -> jiritsu_cpp_logrec [00106750]
run [0010d1c8] -> jiritsu_cpp_logrec [00106750]
run [0010d1c8] -> req [00106b50]
run [0010d1c8] -> usleep [00106b40]
sys_set_timeofday [001084ec] -> memset [00106460]
sys_set_timeofday [001084ec] -> __snprintf_chk [00106530]
sys_set_timeofday [001084ec] -> ExecShellNew [00106f10]
sys_set_timeofday [001084ec] -> jiritsu_cpp_logrec [00106150]
sys_set_timeofday [001084ec] -> sync [001063c0]
sys_set_timeofday [001084ec] -> __stack_chk_fail [00106260]

--- ALL GLOBAL REFERENCES ---
0014af90 | PTR___stack_chk_guard_0014af90 | ldr x0,[x21, #0xf90]
0014c0c8 | __stack_chk_guard | ldr x1,[x0]
00108684 | LAB_00108684 | cbz w0,0x00108684
00108728 | LAB_00108728 | b.eq 0x00108728
0014af90 | PTR___stack_chk_guard_0014af90 | ldr x21,[x21, #0xf90]
0014c0c8 | __stack_chk_guard | ldr x1,[x21]
00108848 | LAB_00108848 | b.eq 0x00108848
00113197 | s_/tmp/jmode_00113197 | mov x0,x19
00108760 | LAB_00108760 | cbnz w0,0x00108760
001086b4 | LAB_001086b4 | cbz w0,0x001086b4
00108660 | LAB_00108660 | b 0x00108660
001086ec | LAB_001086ec | b.ne 0x001086ec
00108710 | LAB_00108710 | b.eq 0x00108710
00108664 | LAB_00108664 | b.eq 0x00108664
00108664 | LAB_00108664 | b 0x00108664
00108718 | LAB_00108718 | b.ne 0x00108718
00108720 | LAB_00108720 | b.eq 0x00108720
001086d8 | LAB_001086d8 | b 0x001086d8
0010883c | default | b.hi 0x0010883c
00113480 | switchdataD_00113480 | ldrb w0,[x0, w1, UXTW ]
00108750 | caseD_0 | br x0
00108768 | caseD_1 | br x0
001087e4 | caseD_2 | br x0
001087fc | caseD_3 | br x0
00108814 | caseD_4 | br x0
00113197 | s_/tmp/jmode_00113197 | add x0,x0,#0x197
001086ac | LAB_001086ac | cbnz w0,0x001086ac
00113469 | DAT_00113469 | add x1,x1,#0x469
00108664 | LAB_00108664 | cbz w0,0x00108664
0010882c | LAB_0010882c | tbz w24,#0x7,0x0010882c
00113475 | DAT_00113475 | add x4,x4,#0x475
0011346c | DAT_0011346c | add x1,x1,#0x46c
0010877c | LAB_0010877c | b 0x0010877c
0011346f | DAT_0011346f | add x1,x1,#0x46f
00113472 | DAT_00113472 | add x1,x1,#0x472
00113479 | DAT_00113479 | add x4,x4,#0x479
001087ac | LAB_001087ac | b 0x001087ac
0010ae78 | LAB_0010ae78 | cbnz w0,0x0010ae78
0010adf0 | LAB_0010adf0 | cbz w1,0x0010adf0
0010ae50 | LAB_0010ae50 | b.eq 0x0010ae50
0010ae38 | LAB_0010ae38 | b 0x0010ae38
00113485 | DAT_00113485 | mov x0,x21
0010ae20 | LAB_0010ae20 | cbnz w0,0x0010ae20
00113485 | DAT_00113485 | add x1,x20,#0x485
001134af | s_/dev/nflasha6_001134af | add x0,x0,#0x4af
0010ae34 | LAB_0010ae34 | cbz w0,0x0010ae34
0010ade8 | LAB_0010ade8 | b 0x0010ade8
0010ae04 | LAB_0010ae04 | cbz w0,0x0010ae04
00113485 | DAT_00113485 | mov x0,x20
0010ae9c | LAB_0010ae9c | cbnz w0,0x0010ae9c
0010ae8c | LAB_0010ae8c | cbz w1,0x0010ae8c
0010ade4 | LAB_0010ade4 | b.ne 0x0010ade4
0010ae90 | LAB_0010ae90 | b 0x0010ae90
0014af90 | PTR___stack_chk_guard_0014af90 | ldr x0,[x20, #0xf90]
001088a8 | LAB_001088a8 | cbz w0,0x001088a8
001089f4 | LAB_001089f4 | b.eq 0x001089f4
00108934 | LAB_00108934 | b 0x00108934
00113485 | DAT_00113485 | mov x0,x19
001088d8 | LAB_001088d8 | cbz w0,0x001088d8
00113492 | s_cmd_format:_folder_name_00113492 | add x1,x1,#0x492
001088a0 | LAB_001088a0 | b 0x001088a0
001134aa | DAT_001134aa | add x0,x0,#0x4aa
001088c0 | LAB_001088c0 | cbnz w0,0x001088c0
00108954 | LAB_00108954 | b.eq 0x00108954
0014bc58 | DAT_0014bc58 | ldr x0,[x0, #0xc58]
00108970 | LAB_00108970 | cbnz x0,0x00108970
00113485 | DAT_00113485 | add x0,x21,#0x485
00108994 | LAB_00108994 | cbz w0,0x00108994
00108b70 | LAB_00108b70 | b.eq 0x00108b70
001134d5 | s_cmd_format:_sys_rm_tree_err=%d_001134d5 | add x1,x1,#0x4d5
0014af90 | PTR___stack_chk_guard_0014af90 | ldr x20,[x20, #0xf90]
0014c0c8 | __stack_chk_guard | ldr x1,[x20]
00108b78 | LAB_00108b78 | b.eq 0x00108b78
00113485 | DAT_00113485 | mov x1,x19
001088fc | LAB_001088fc | cbz w0,0x001088fc
00108908 | LAB_00108908 | b.eq 0x00108908
001134bd | s_cmd_format:_thread_stop_001134bd | add x1,x1,#0x4bd
001134f4 | s_/tmp/jbusy_001134f4 | add x0,x0,#0x4f4
001089c4 | LAB_001089c4 | cbz w0,0x001089c4
001089c4 | LAB_001089c4 | b.eq 0x001089c4
001134ff | s_cmd_format:_delete_jbusy=%d_001134ff | add x1,x1,#0x4ff
0010892c | LAB_0010892c | b 0x0010892c
00108b68 | LAB_00108b68 | cbz w0,0x00108b68
00108b68 | LAB_00108b68 | b.eq 0x00108b68
0011351b | s_[cmd_format]_delete_jbusy_error._0011351b | add x1,x1,#0x51b
001088d0 | LAB_001088d0 | tbnz w0,#0x1f,0x001088d0
00108a64 | LAB_00108a64 | cbnz w0,0x00108a64
00108a80 | LAB_00108a80 | b.ne 0x00108a80
00113485 | DAT_00113485 | mov x1,x21
00108a80 | LAB_00108a80 | cbz w0,0x00108a80
00108968 | LAB_00108968 | b 0x00108968
001088d0 | LAB_001088d0 | b 0x001088d0
00108ab0 | LAB_00108ab0 | cbnz x0,0x00108ab0
00113541 | s_cmd_format:_opendir_00113541 | add x1,x1,#0x541
00108b2c | LAB_00108b2c | cbz x0,0x00108b2c
00108aec | LAB_00108aec | b.ne 0x00108aec
00108ab0 | LAB_00108ab0 | b.eq 0x00108ab0
00113555 | s_cmd_format:_exist_00113555 | add x1,x1,#0x555
00113567 | s_cmd_format:_exist:_%s_00113567 | add x1,x1,#0x567
00108b64 | LAB_00108b64 | tbz w0,#0x1f,0x00108b64
0011357d | s_[ERROR]_JBUSY_exists_check_error_0011357d | add x1,x1,#0x57d
00108b24 | LAB_00108b24 | b 0x00108b24
0014af90 | PTR___stack_chk_guard_0014af90 | ldr x0,[x19, #0xf90]
00108c38 | LAB_00108c38 | b.ne 0x00108c38
00108c10 | LAB_00108c10 | cbnz w0,0x00108c10
00108c38 | LAB_00108c38 | b.eq 0x00108c38
001135aa | s_cmd_start:_jmode_err_not_Manual_001135aa | add x1,x1,#0x5aa
00108c14 | LAB_00108c14 | b 0x00108c14
0014af90 | PTR___stack_chk_guard_0014af90 | ldr x19,[x19, #0xf90]
0014c0c8 | __stack_chk_guard | ldr x1,[x19]
00108e48 | LAB_00108e48 | b.eq 0x00108e48
0014bc58 | DAT_0014bc58 | ldr x0,[x20, #0xc58]
00108c5c | LAB_00108c5c | cbnz x0,0x00108c5c
001135ca | s_cmd_start:_g_pImJInst_is_NULL_001135ca | add x1,x1,#0x5ca
00108cac | LAB_00108cac | b.ne 0x00108cac
00108cac | LAB_00108cac | b.eq 0x00108cac
00108c74 | LAB_00108c74 | b.ne 0x00108c74
00113719 | s_cmd_start:_Thred_create_fail_00113719 | add x1,x1,#0x719
00108cc4 | LAB_00108cc4 | cbz w0,0x00108cc4
00108e34 | LAB_00108e34 | b.eq 0x00108e34
00108e14 | caseD_3 | b.hi 0x00108e14
00113738 | switchdataD_00113738 | ldrb w0,[x1, w0, UXTW ]
00108cf4 | caseD_2 | br x0
00108e14 | caseD_3 | br x0
00108cfc | caseD_b | br x0
00108d14 | caseD_c | br x0
00108d2c | caseD_f | br x0
00108d3c | caseD_10 | br x0
00108d54 | caseD_11 | br x0
00108d6c | caseD_12 | br x0
00108d84 | caseD_13 | br x0
00108d9c | caseD_14 | br x0
00108db4 | caseD_18 | br x0
00108dcc | caseD_19 | br x0
00108de4 | caseD_1a | br x0
00108dfc | caseD_1c | br x0
00108e40 | caseD_1d | br x0
001135e8 | s_cmd_start:_DIR_MOUNT_FAIL_001135e8 | add x1,x1,#0x5e8
00113602 | s_cmd_start:_DIR_NOTHING_00113602 | add x1,x1,#0x602
00113619 | s_cmd_start:_JMODE_OPEN_FAIL_00113619 | add x1,x1,#0x619
00108c04 | LAB_00108c04 | b 0x00108c04
00113634 | s_cmd_start:_SCR_CREATE_FAIL_00113634 | add x1,x1,#0x634
0011364f | s_cmd_start:_SCR_LOAD_FAIL_0011364f | add x1,x1,#0x64f
00113668 | s_cmd_start:_SO_OPEN_FAIL_00113668 | add x1,x1,#0x668
00113680 | s_cmd_start:_SYM_LOAD_FAIL_00113680 | add x1,x1,#0x680
00113699 | s_cmd_start:_SYM_SCR_FAIL_00113699 | add x1,x1,#0x699
001136b1 | s_cmd_start:_RUN_FAIL_001136b1 | add x1,x1,#0x6b1
001136c5 | s_cmd_start:_RUN_START_001136c5 | add x1,x1,#0x6c5
001136da | s_cmd_start:_RUN_BUSY_001136da | add x1,x1,#0x6da
001136ee | s_cmd_start:_SYM_RUN_FAIL_001136ee | add x1,x1,#0x6ee
00113706 | s_cmd_start:_status_00113706 | add x1,x1,#0x706
00108c18 | LAB_00108c18 | b 0x00108c18
0010943c | LAB_0010943c | b.ls 0x0010943c
0011389f | s_cmd_factory:_access_size_over_0011389f | add x1,x1,#0x89f
00109450 | LAB_00109450 | b 0x00109450
0010946c | LAB_0010946c | b.eq 0x0010946c
00109498 | LAB_00109498 | b.eq 0x00109498
001094f0 | LAB_001094f0 | b.eq 0x001094f0
001094b8 | LAB_001094b8 | b.hi 0x001094b8
001094c4 | LAB_001094c4 | cbz w19,0x001094c4
00109450 | LAB_00109450 | b.ne 0x00109450
001094c4 | LAB_001094c4 | b 0x001094c4
00109474 | LAB_00109474 | b.cs 0x00109474
001138bd | s_cmd_factory:_data_not_enogth_001138bd | add x1,x1,#0x8bd
00109430 | LAB_00109430 | b 0x00109430
001094f8 | LAB_001094f8 | cbz w0,0x001094f8
001138da | s_cmd_factory:_wai_sem_001138da | add x1,x1,#0x8da
00109454 | LAB_00109454 | b 0x00109454
0010952c | LAB_0010952c | cbz w23,0x0010952c
0010954c | LAB_0010954c | b.eq 0x0010954c
00109568 | LAB_00109568 | cbz w0,0x00109568
001138ef | s_cmd_factory:_sig_sem_001138ef | add x1,x1,#0x8ef
00109504 | LAB_00109504 | b 0x00109504
00109544 | LAB_00109544 | b 0x00109544
00109458 | LAB_00109458 | b 0x00109458
0014b228 | PTR_memset_0014b228 | ldr x17,[x16, #0x228]
0014b128 | PTR___stack_chk_fail_0014b128 | ldr x17,[x16, #0x128]
0014b0b0 | PTR_sys_file_chk_exist_0014b0b0 | ldr x17,[x16, #0xb0]
0014b078 | PTR_mode_file_read_0014b078 | ldr x17,[x16, #0x78]
0014b478 | PTR_sys_file_remove_0014b478 | ldr x17,[x16, #0x478]
0014b320 | PTR_strcpy_0014b320 | ldr x17,[x16, #0x320]
0014b290 | PTR___snprintf_chk_0014b290 | ldr x17,[x16, #0x290]
0014b0d0 | PTR_mode_file_write_0014b0d0 | ldr x17,[x16, #0xd0]
0014b090 | PTR_sys_mount_0014b090 | ldr x17,[x16, #0x90]
0014b378 | PTR_sys_dir_create_0014b378 | ldr x17,[x16, #0x378]
0014b7f8 | PTR_sys_umount_0014b7f8 | ldr x17,[x16, #0x7f8]
0014b1b0 | PTR_sys_media_mount_0014b1b0 | ldr x17,[x16, #0x1b0]
0014b3a0 | PTR_jiritsu_cpp_logrec_0014b3a0 | ldr x17,[x16, #0x3a0]
0014b380 | PTR_sys_rm_tree_0014b380 | ldr x17,[x16, #0x380]
0014b0a0 | PTR_jiritsu_cpp_logrec_0014b0a0 | ldr x17,[x16, #0xa0]
0014b2a8 | PTR_stop_0014b2a8 | ldr x17,[x16, #0x2a8]
0014b3b8 | PTR_unlink_0014b3b8 | ldr x17,[x16, #0x3b8]
0014b5d0 | PTR___errno_location_0014b5d0 | ldr x17,[x16, #0x5d0]
0014b168 | PTR_open_0014b168 | ldr x17,[x16, #0x168]
0014b648 | PTR_close_0014b648 | ldr x17,[x16, #0x648]
0014b498 | PTR_fdopendir_0014b498 | ldr x17,[x16, #0x498]
0014b468 | PTR_readdir_0014b468 | ldr x17,[x16, #0x468]
0014b108 | PTR_strlen_0014b108 | ldr x17,[x16, #0x108]
0014b508 | PTR_jiritsu_cppdump_logrec_0014b508 | ldr x17,[x16, #0x508]
0014b358 | PTR_closedir_0014b358 | ldr x17,[x16, #0x358]
0014b690 | PTR_init_0014b690 | ldr x17,[x16, #0x690]
0014b598 | PTR_usleep_0014b598 | ldr x17,[x16, #0x598]
0014b328 | PTR_run_0014b328 | ldr x17,[x16, #0x328]
0014b408 | PTR_sys_set_timeofday_0014b408 | ldr x17,[x16, #0x408]
0014b080 | PTR_osal_wai_sem_tmo_0014b080 | ldr x17,[x16, #0x80]
0014b7d0 | PTR_osal_sig_sem_0014b7d0 | ldr x17,[x16, #0x7d0]
0014b038 | PTR_memcpy_0014b038 | ldr x17,[x16, #0x38]
0014c0c8 | __stack_chk_guard | ldr x0,[x19, #0xf90]
001082b0 | LAB_001082b0 | cbz w0,0x001082b0
001082b0 | LAB_001082b0 | b.eq 0x001082b0
0011336a | s_sys_file_chk_exist:_stat_errno_=_0011336a | add x1,x1,#0x36a
0011338e | s_sys_file_chk_exist:_stat_file_0011338e | add x1,x1,#0x38e
0014c0c8 | __stack_chk_guard | ldr x2,[x19]
001082cc | LAB_001082cc | b.eq 0x001082cc
001081d4 | LAB_001081d4 | tbz w0,#0x1f,0x001081d4
0011332e | s_mode_file_read:_open_err_file_pa_0011332e | add x1,x1,#0x32e
0010821c | LAB_0010821c | tbz w19,#0x1f,0x0010821c
00113351 | s_mode_file_read:_read_err_00113351 | add x1,x1,#0x351
001081c0 | LAB_001081c0 | b 0x001081c0
001081c4 | LAB_001081c4 | b 0x001081c4
001083b8 | LAB_001083b8 | cbnz w0,0x001083b8
001083a8 | LAB_001083a8 | cbz w0,0x001083a8
001133cb | s_sys_file_remove:_001133cb | add x1,x1,#0x3cb
001133dc | s_remove_err_file_001133dc | add x1,x1,#0x3dc
001083a8 | LAB_001083a8 | b 0x001083a8
00101242 | __DT_SYMTAB[117].st_size+2 | movk w1,#0x10, LSL #16
00108118 | LAB_00108118 | tbz w0,#0x1f,0x00108118
001132ef | s_mode_file_write:_open_err_file_p_001132ef | add x1,x1,#0x2ef
00108170 | LAB_00108170 | b.eq 0x00108170
00113313 | s_mode_file_write:_write_err_00113313 | add x1,x1,#0x313
00108104 | LAB_00108104 | b 0x00108104
00108108 | LAB_00108108 | b 0x00108108
001132ea | DAT_001132ea | add x2,x2,#0x2ea
00107954 | LAB_00107954 | cbz w0,0x00107954
00113211 | s_sys_dir_create:_00113211 | add x1,x1,#0x211
00113221 | s_mkdir_err_dir_00113221 | add x1,x1,#0x221
0014af90 | PTR___stack_chk_guard_0014af90 | ldr x1,[x20, #0xf90]
0014c0c8 | __stack_chk_guard | ldr x2,[x1]
00113754 | DAT_00113754 | add x1,x1,#0x754
0010fd98 | LAB_0010fd98 | cbnz w0,0x0010fd98
0010fce0 | LAB_0010fce0 | tbz w0,#0x1f,0x0010fce0
001372c8 | s_mountInfoLoad_error._001372c8 | add x1,x1,#0x2c8
0014af78 | PTR_vtable_0014af78 | ldr x1,[x1, #0xf78]
0014af80 | PTR_~FileAccessException_0014af80 | ldr x2,[x2, #0xf80]
0010f520 | ~FileAccessException | ldr x2,[x2, #0xf80]
0014ad38 | PTR_~FileAccessException_0014ad38 | str x1,[x22]
0014afc8 | PTR_typeinfo_0014afc8 | ldr x1,[x1, #0xfc8]
0014ad10 | typeinfo | ldr x1,[x1, #0xfc8]
0010fd48 | LAB_0010fd48 | cbz w0,0x0010fd48
0010fd48 | LAB_0010fd48 | b.eq 0x0010fd48
001372dd | s_[Fsys]Fsys_Unmount_error._001372dd | add x1,x1,#0x2dd
0014af78 | PTR_vtable_0014af78 | ldr x0,[x0, #0xf78]
0014ad38 | PTR_~FileAccessException_0014ad38 | str x0,[x22]
0010fe3c | LAB_0010fe3c | tbz w0,#0x1f,0x0010fe3c
001372f7 | s_mountInfoDelete_error._001372f7 | add x1,x1,#0x2f7
0010fe3c | LAB_0010fe3c | cbz w0,0x0010fe3c
0010fe3c | LAB_0010fe3c | b.eq 0x0010fe3c
0013730e | s_[POSIX]umount_error._0013730e | add x1,x1,#0x30e
0010fe58 | LAB_0010fe58 | b.eq 0x0010fe58
00106cb0 | umount | b 0x00106cb0
0014af90 | PTR___stack_chk_guard_0014af90 | ldr x0,[x23, #0xf90]
0010ad68 | LAB_0010ad68 | cbz w21,0x0010ad68
0010acf8 | LAB_0010acf8 | cbnz w0,0x0010acf8
0010ad90 | LAB_0010ad90 | cbz w0,0x0010ad90
0010ad88 | LAB_0010ad88 | b.eq 0x0010ad88
00113c80 | DAT_00113c80 | add x4,x4,#0xc80
00113754 | DAT_00113754 | mov x2,x19
0010ad14 | LAB_0010ad14 | cbnz w0,0x0010ad14
0014af90 | PTR___stack_chk_guard_0014af90 | ldr x1,[x23, #0xf90]
0014c0c8 | __stack_chk_guard | ldr x1,[x23, #0xf90]
0014c0c8 | __stack_chk_guard | ldr x3,[x1]
0010ada0 | LAB_0010ada0 | b.eq 0x0010ada0
00113c84 | DAT_00113c84 | add x4,x4,#0xc84
0010acf4 | LAB_0010acf4 | cbz w0,0x0010acf4
0010acf8 | LAB_0010acf8 | b 0x0010acf8
00113754 | DAT_00113754 | add x0,x0,#0x754
0010ad98 | LAB_0010ad98 | cbnz w0,0x0010ad98
0010acf4 | LAB_0010acf4 | b.ne 0x0010acf4
0010ad60 | LAB_0010ad60 | b 0x0010ad60
0014b678 | PTR___xstat_0014b678 | ldr x17,[x16, #0x678]
00107354 | LAB_00107354 | b.eq 0x00107354
0014af90 | PTR___stack_chk_guard_0014af90 | ldr x2,[x1, #0xf90]
0014c0c8 | __stack_chk_guard | ldr x2,[x1, #0xf90]
0014c0c8 | __stack_chk_guard | ldr x3,[x2]
00107b7c | LAB_00107b7c | cbnz x0,0x00107b7c
0011322f | s_sys_rm_tree:_path_0011322f | add x1,x1,#0x22f
0014af90 | PTR___stack_chk_guard_0014af90 | ldr x0,[x25, #0xf90]
0014c0c8 | __stack_chk_guard | ldr x0,[x25, #0xf90]
0014c0c8 | __stack_chk_guard | ldr x2,[x0]
00107cec | LAB_00107cec | b.eq 0x00107cec
00107c1c | LAB_00107c1c | cbz x0,0x00107c1c
00107cdc | LAB_00107cdc | cbz x0,0x00107cdc
00107bd4 | LAB_00107bd4 | b.ne 0x00107bd4
00107b98 | LAB_00107b98 | b.eq 0x00107b98
0011326f | s_%s/%s_0011326f | mov x4,x22
00107ca0 | LAB_00107ca0 | b.ne 0x00107ca0
00107c58 | LAB_00107c58 | cbz w0,0x00107c58
00107b60 | LAB_00107b60 | b 0x00107b60
00113241 | s_sys_rm_tree:_opendir_00113241 | add x1,x1,#0x241
00113256 | s_sys_rm_tree:_opendir:_%s_00113256 | add x1,x1,#0x256
00107b98 | LAB_00107b98 | cbz w0,0x00107b98
00113275 | s_sys_rm_tree:_rmdir_00113275 | add x1,x1,#0x275
00113288 | s_sys_rm_tree:_rmdir:_%s_00113288 | add x1,x1,#0x288
00107c10 | LAB_00107c10 | b 0x00107c10
0011329f | s_sys_rm_tree:_unlink_0011329f | add x1,x1,#0x29f
001132b3 | s_sys_rm_tree:_unlink:_%s_001132b3 | add x1,x1,#0x2b3
00107c94 | LAB_00107c94 | b 0x00107c94
0014c0c8 | __stack_chk_guard | ldr x3,[x19]
001073c8 | LAB_001073c8 | b.eq 0x001073c8
001139a6 | s_/tmp/jiritsu/tmmc.jit_001139a6 | add x4,x4,#0x9a6
001139d2 | s_/tmp/jiritsu/libJit.so_001139d2 | add x3,x3,#0x9d2
0010d34c | LAB_0010d34c | cbz w0,0x0010d34c
00136ed1 | s_IMJ_REQ_EXIT_req_failed_00136ed1 | add x1,x1,#0xed1
0010d384 | LAB_0010d384 | b.eq 0x0010d384
0010d378 | LAB_0010d378 | b.eq 0x0010d378
0010d358 | LAB_0010d358 | b 0x0010d358
00136ee9 | s_IMJ_REQ_EXIT_load_failed_00136ee9 | add x1,x1,#0xee9
0010d32c | LAB_0010d32c | b 0x0010d32c
00136f02 | s_IMJ_REQ_EXIT_issued_00136f02 | add x1,x1,#0xf02
0010d33c | LAB_0010d33c | b 0x0010d33c
0014c0c8 | __stack_chk_guard | ldr x4,[x19]
001072ec | LAB_001072ec | b.eq 0x001072ec
0010c534 | LAB_0010c534 | cbz w0,0x0010c534
00136701 | s_alloc_qid_failed(%d)_00136701 | add x1,x1,#0x701
0014c0c8 | __stack_chk_guard | ldr x0,[x20, #0xf90]
0010c5f8 | LAB_0010c5f8 | b.eq 0x0010c5f8
0011348a | s_jiritsu_0011348a | str x1,[sp, #0x20]
0014af88 | PTR_jiritsu_thread_0014af88 | ldr x1,[x1, #0xf88]
001077ec | jiritsu_thread | str x1,[sp, #0x30]
00136716 | s_[JIT]_jiritsu_thread_create_B._00136716 | add x1,x1,#0x716
0010c590 | LAB_0010c590 | tbz w0,#0x1f,0x0010c590
00136736 | s_create_thread_failed:_%d_00136736 | add x1,x1,#0x736
0010c508 | LAB_0010c508 | b 0x0010c508
0013674f | s_[JIT]_jiritsu_thread_create_E._0013674f | add x1,x1,#0x74f
0013676f | s_MAIN()_0013676f | add x5,x5,#0x76f
0010c5e4 | LAB_0010c5e4 | cbz w0,0x0010c5e4
00136776 | s_IMJ_REQ_LOAD_failed_00136776 | add x1,x1,#0x776
0010c510 | LAB_0010c510 | b 0x0010c510
0013678a | s_IMJ_REQ_LOAD_issued_0013678a | add x1,x1,#0x78a
0010c518 | LAB_0010c518 | b 0x0010c518
0010d208 | LAB_0010d208 | b.hi 0x0010d208
00136e69 | s_IMJ_REQ_RUN_busy_00136e69 | add x1,x1,#0xe69
0010d25c | LAB_0010d25c | b 0x0010d25c
0010d218 | LAB_0010d218 | cbnz x1,0x0010d218
0013676f | s_MAIN()_0013676f | mov x5,x20
001139a6 | s_/tmp/jiritsu/tmmc.jit_001139a6 | add x4,x22,#0x9a6
001139d2 | s_/tmp/jiritsu/libJit.so_001139d2 | add x3,x21,#0x9d2
0010d270 | LAB_0010d270 | cbz w0,0x0010d270
00136e7a | s_IMJ_REQ_LOAD_req_failed_00136e7a | add x1,x1,#0xe7a
0010d2b8 | LAB_0010d2b8 | b.eq 0x0010d2b8
0010d2a8 | LAB_0010d2a8 | b.eq 0x0010d2a8
0010d27c | LAB_0010d27c | b 0x0010d27c
00136ea5 | s_IMJ_REQ_RUN_issued_00136ea5 | add x1,x1,#0xea5
0010d1f8 | LAB_0010d1f8 | b 0x0010d1f8
00136eb8 | s_IMJ_REQ_LOAD_load_failed_00136eb8 | add x1,x1,#0xeb8
0010d1fc | LAB_0010d1fc | b 0x0010d1fc
0010d29c | LAB_0010d29c | cbz w0,0x0010d29c
00136e92 | s_IMJ_REQ_RUN_failed_00136e92 | add x1,x1,#0xe92
0010d24c | LAB_0010d24c | b 0x0010d24c
00113442 | s_/bin/date_-s_%02d%02d%02d%02d%04_00113442 | add x4,x4,#0x442
001085a8 | LAB_001085a8 | cbz w0,0x001085a8
00113423 | s_ExecShell_err(NULL)_ret_=_0x%x_00113423 | add x1,x1,#0x423
001085c8 | LAB_001085c8 | b.eq 0x001085c8

END OF REPORT
