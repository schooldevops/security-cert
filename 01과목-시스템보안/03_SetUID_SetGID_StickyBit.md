# 03. SetUID, SetGID, Sticky Bit의 개념과 보안상 위험성

## 📋 개요

SetUID, SetGID, Sticky Bit는 리눅스/유닉스 시스템의 특수 권한으로, 일반 권한(rwx)을 넘어서는 고급 접근 제어를 제공합니다. 이들은 시스템 관리와 보안에 중요한 역할을 하지만, 잘못 설정되거나 악용될 경우 심각한 보안 취약점이 될 수 있습니다.

## 📚 상세 내용

### 1. SetUID (Set User ID)

**정의**: 파일 실행 시 파일 소유자의 권한으로 실행됩니다.

**권한 표기**:
```bash
-rwsr-xr-x  # 's' = SetUID 설정
-rwSr-xr-x  # 'S' = SetUID 설정되었으나 실행 권한 없음 (무효)
```

**설정 방법**:
```bash
# 심볼릭 모드
chmod u+s /usr/bin/passwd

# 숫자 모드 (4xxx)
chmod 4755 /usr/bin/passwd
```

**실제 사용 예시**:
```bash
$ ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root 68208 Jan 15 2024 /usr/bin/passwd

# 일반 사용자가 실행해도 root 권한으로 동작
$ passwd
# /etc/shadow 파일 수정 가능 (root만 쓰기 가능)
```

**동작 원리**:
```c
// passwd 프로그램 실행 시
Real UID (RUID): 1000 (실제 사용자)
Effective UID (EUID): 0 (파일 소유자 = root)
→ EUID로 권한 검사 수행
```

**보안 위험**:
```bash
# 위험한 SetUID 파일 예시
-rwsr-xr-x 1 root root /bin/bash  # 매우 위험!
# 일반 사용자가 root 셸 획득 가능

# 취약한 SetUID 프로그램
-rwsr-xr-x 1 root root /tmp/exploit
# 버퍼 오버플로우 등으로 root 권한 탈취
```

### 2. SetGID (Set Group ID)

**파일에 적용**:
```bash
-rwxr-sr-x  # 's' = SetGID 설정
-rwxr-Sr-x  # 'S' = SetGID 설정되었으나 실행 권한 없음
```

**설정 방법**:
```bash
# 심볼릭 모드
chmod g+s /usr/bin/wall

# 숫자 모드 (2xxx)
chmod 2755 /usr/bin/wall
```

**파일 실행 시**:
```bash
$ ls -l /usr/bin/wall
-rwxr-sr-x 1 root tty 30800 Jan 15 2024 /usr/bin/wall

# 실행 시 tty 그룹 권한으로 동작
# 모든 터미널에 메시지 전송 가능
```

**디렉토리에 적용**:
```bash
drwxrwsr-x 2 user developers 4096 Jan 15 10:00 /project/

# 효과: 디렉토리 내 생성되는 파일이 디렉토리 그룹 소유권 상속
```

**실전 예시**:
```bash
# 공유 프로젝트 디렉토리 설정
mkdir /shared/project
chgrp developers /shared/project
chmod 2775 /shared/project

# 결과
$ touch /shared/project/newfile.txt
$ ls -l /shared/project/newfile.txt
-rw-rw-r-- 1 alice developers 0 Jan 15 10:30 newfile.txt
# 그룹이 자동으로 'developers'로 설정됨
```

### 3. Sticky Bit

**정의**: 디렉토리에 설정 시 파일 소유자만 자신의 파일을 삭제할 수 있습니다.

**권한 표기**:
```bash
drwxrwxrwt  # 't' = Sticky Bit 설정
drwxrwxrwT  # 'T' = Sticky Bit 설정되었으나 실행 권한 없음
```

**설정 방법**:
```bash
# 심볼릭 모드
chmod +t /tmp

# 숫자 모드 (1xxx)
chmod 1777 /tmp
```

**실제 사용 예시**:
```bash
$ ls -ld /tmp
drwxrwxrwt 15 root root 4096 Jan 15 10:00 /tmp

# 모든 사용자가 파일 생성 가능
$ touch /tmp/alice_file.txt

# 다른 사용자는 삭제 불가
$ rm /tmp/alice_file.txt  # bob 사용자
rm: cannot remove '/tmp/alice_file.txt': Operation not permitted
```

**Sticky Bit 없을 때의 문제**:
```bash
# Sticky Bit 제거
chmod 777 /tmp  # 위험!

# 누구나 타인의 파일 삭제 가능
$ rm /tmp/alice_file.txt  # bob이 alice 파일 삭제 가능
```

### 4. 특수 권한 조합

**숫자 권한 체계**:
```
┌─────────┬──────────┬──────────┬──────────┐
│ 특수권한 │ 소유자   │ 그룹     │ 기타     │
├─────────┼──────────┼──────────┼──────────┤
│ 4 2 1   │ 4 2 1    │ 4 2 1    │ 4 2 1    │
│ S S S   │ r w x    │ r w x    │ r w x    │
│ U G T   │          │          │          │
└─────────┴──────────┴──────────┴──────────┘

예시:
6755 = SetUID + SetGID + rwxr-xr-x
4750 = SetUID + rwxr-x---
2770 = SetGID + rwxrwx---
1777 = Sticky Bit + rwxrwxrwx
```

**실전 예시**:
```bash
# SetUID + SetGID
chmod 6755 program
-rwsr-sr-x

# SetUID + Sticky Bit (드물게 사용)
chmod 5755 program
-rwsr-xr-t

# 모든 특수 권한
chmod 7755 program
-rwsr-sr-t
```

### 5. 보안 취약점 및 공격 기법

**취약한 SetUID 프로그램 악용**:
```c
// 취약한 SetUID 프로그램 예시
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[]) {
    char command[100];
    sprintf(command, "/bin/cat %s", argv[1]);  // 위험!
    system(command);  // 셸 인젝션 가능
    return 0;
}

// 공격 예시
$ ./vulnerable_program "/etc/passwd; /bin/sh"
# root 셸 획득
```

**Race Condition 공격**:
```bash
# 취약한 SetUID 프로그램
# 1. 파일 존재 확인 (access)
# 2. 파일 열기 (open)

# 공격: 1과 2 사이에 심볼릭 링크 변경
while true; do
    ln -sf /etc/passwd /tmp/target
    ln -sf /tmp/dummy /tmp/target
done
```

**환경 변수 조작**:
```bash
# 취약한 SetUID 프로그램이 상대 경로 사용 시
export PATH=/tmp:$PATH
# /tmp에 악의적인 프로그램 배치
```

### 6. 보안 강화 방법

**SetUID 파일 최소화**:
```bash
# 불필요한 SetUID 제거
chmod u-s /path/to/file

# 시스템 전체 SetUID 파일 점검
find / -type f -perm -4000 -ls 2>/dev/null > setuid_files.txt
```

**안전한 프로그래밍**:
```c
// 안전한 SetUID 프로그램 작성
#include <unistd.h>

int main() {
    // EUID를 RUID로 변경 (권한 포기)
    setuid(getuid());
    
    // 환경 변수 초기화
    clearenv();
    
    // 절대 경로 사용
    execl("/bin/ls", "ls", "-l", NULL);
    
    return 0;
}
```

**파일 시스템 마운트 옵션**:
```bash
# /etc/fstab에서 nosuid 옵션 사용
/dev/sda1 /home ext4 defaults,nosuid 0 2

# 임시 디렉토리 보호
/dev/sda2 /tmp ext4 defaults,nosuid,noexec 0 2
```

## 🔗 출처 및 참고자료

1. **공식 문서**:
   - [Linux man pages - chmod(1)](https://man7.org/linux/man-pages/man1/chmod.1.html)
   - [POSIX setuid specification](https://pubs.opengroup.org/onlinepubs/9699919799/)

2. **보안 가이드**:
   - CIS Benchmark - File Permissions
   - OWASP - Insecure File Permissions

3. **참고 논문**:
   - "Setuid Demystified" - Hao Chen et al. (USENIX Security 2002)

4. **참고 도서**:
   - "The Art of Software Security Assessment" - Mark Dowd

## 💡 핵심 과제

### 과제 1: SetUID 파일 감사
```bash
#!/bin/bash
# setuid_audit.sh

echo "=== SetUID 파일 목록 ==="
find / -type f -perm -4000 -ls 2>/dev/null | \
    awk '{print $3, $11}' | \
    sort -k2

echo -e "\n=== 의심스러운 SetUID 파일 ==="
find /tmp /home -type f -perm -4000 2>/dev/null
```

### 과제 2: 안전한 공유 디렉토리 구성
```bash
#!/bin/bash
# setup_shared_dir.sh

SHARED_DIR="/shared/team"
GROUP="developers"

# 디렉토리 생성
mkdir -p $SHARED_DIR

# 그룹 소유권 설정
chgrp $GROUP $SHARED_DIR

# SetGID + Sticky Bit 설정
chmod 3770 $SHARED_DIR

echo "공유 디렉토리 설정 완료"
ls -ld $SHARED_DIR
```

### 과제 3: 취약점 스캔
```bash
#!/bin/bash
# vuln_scan.sh

echo "=== World-writable SetUID 파일 (매우 위험) ==="
find / -type f -perm -4002 2>/dev/null

echo -e "\n=== /tmp의 SetUID 파일 (위험) ==="
find /tmp -type f \( -perm -4000 -o -perm -2000 \) 2>/dev/null

echo -e "\n=== 소유자 없는 SetUID 파일 ==="
find / -type f -perm -4000 -nouser 2>/dev/null
```

## 📝 주요 기출문제

### 문제 1 (2024년 기출)
**문제**: SetUID가 설정된 파일의 권한이 `-rwsr-xr-x`일 때, 이 파일을 실행하는 일반 사용자의 Effective UID는?

1. 실행하는 사용자의 UID
2. 파일 소유자의 UID
3. 파일 그룹의 GID
4. 0 (root)

**정답**: 2번

**해설**: SetUID가 설정된 파일은 실행 시 파일 소유자의 권한으로 실행됩니다. Effective UID(EUID)는 파일 소유자의 UID가 되며, 이를 통해 권한 검사가 수행됩니다.

---

### 문제 2 (2023년 기출)
**문제**: `/tmp` 디렉토리에 Sticky Bit가 설정되어 있을 때의 효과는?

1. 모든 사용자가 파일을 읽을 수 있다
2. 파일 소유자만 자신의 파일을 삭제할 수 있다
3. 그룹 멤버만 파일을 생성할 수 있다
4. root만 디렉토리에 접근할 수 있다

**정답**: 2번

**해설**: Sticky Bit(t)는 공유 디렉토리에서 파일 소유자와 디렉토리 소유자, root만 파일을 삭제하거나 이름을 변경할 수 있도록 제한합니다. `/tmp`는 모든 사용자가 파일을 생성할 수 있지만, 타인의 파일은 삭제할 수 없습니다.

---

### 문제 3 (2022년 기출)
**문제**: 다음 명령어의 결과로 설정되는 특수 권한은?
```bash
chmod 2755 /shared/project
```

1. SetUID
2. SetGID
3. Sticky Bit
4. ACL

**정답**: 2번

**해설**: 
- 첫 번째 숫자가 특수 권한: 4=SetUID, 2=SetGID, 1=Sticky Bit
- 2755 = SetGID + rwxr-xr-x
- 디렉토리에 SetGID 설정 시 하위 파일이 디렉토리 그룹 소유권 상속

---

### 문제 4 (2024년 기출)
**문제**: SetUID 프로그램의 보안 취약점을 방지하기 위한 방법으로 적절하지 않은 것은?

1. 환경 변수를 초기화한다
2. 절대 경로를 사용한다
3. 모든 프로그램에 SetUID를 설정한다
4. 입력 값을 검증한다

**정답**: 3번

**해설**: SetUID는 필요한 최소한의 프로그램에만 설정해야 합니다. 불필요한 SetUID는 공격 표면을 넓히고 권한 상승 공격의 경로가 될 수 있습니다. 보안 원칙: 최소 권한의 원칙(Principle of Least Privilege)

---

### 문제 5 (2023년 기출)
**문제**: 다음 중 SetUID 파일을 찾는 명령어로 올바른 것은?

1. `find / -perm 4000`
2. `find / -perm -4000`
3. `find / -user root -perm 755`
4. `find / -type d -perm -4000`

**정답**: 2번

**해설**:
- `-perm -4000`: SetUID 비트가 설정된 모든 파일 (다른 권한 무관)
- `-perm 4000`: 정확히 4000 권한만 (실행 권한 없음, 비현실적)
- `-type d`: 디렉토리 검색 (SetUID는 파일에 주로 사용)
- 완전한 명령어: `find / -type f -perm -4000 -ls 2>/dev/null`

---

## 🎯 학습 체크리스트

- [ ] SetUID, SetGID, Sticky Bit의 개념과 차이점 이해
- [ ] 특수 권한 설정 및 확인 방법 숙달
- [ ] 각 특수 권한의 보안 위험성 파악
- [ ] SetUID 프로그램 취약점 공격 기법 학습
- [ ] 안전한 SetUID 프로그램 작성 원칙 이해
- [ ] find 명령어로 특수 권한 파일 탐지
- [ ] 파일 시스템 마운트 옵션(nosuid) 활용
