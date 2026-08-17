1. restore broken syntax
symptom: script fails execute at all
`bash -n rotate_logs.sh`
line break
rotate_logs.sh: line 4: syntax error near unexpected token `do'
rotate_logs.sh: line 4: `log_dir=$2for f in $(ls $log_dir/*.log); do'

2. unsafe file iteration
symptom: files with spaces in filename are not archived correctly
`shellcheck`
SC2045 (error): Iterating over ls output is fragile. Use globs

# for f in $(ls $log_dir/*.log); do
for f in "$log_dir"/*.log; do
让bash自己做 glob

3. unquoted variables
symptom: word splitting
`shellcheck`
add quotation marks
SC2086 (info): Double quote to prevent globbing and word splitting

4. broken counting logic
symptom: archived +1+1 in stead of a number
`bash -x`
initialize variable, count $(())
+ count=+1
+ count=+1+1
+ echo 'Archived +1+1 files'

5. missing argument validation

校验"有没有传对个数的参数"
if [ $# -ne -2 ]
  echo  >&2
  exit 1
fi

校验"传的路径是不是真实存在的目录"
if [ ! -d "$archive_dir" ]
  echo  >&2
  exit 1
fi

没有glob文件，跳出循环
shopt -s nullglob

6. set -euo pipefail
symptom: a failed command doesn't stop the script
发现euo问题整个脚本立刻退出

7. permissions 644->755
symptom: running ./rotate_log.sh fails with "Permission denied
`ls -l rotate_logs.sh`
chmod +x / 755
-rwxr-xr-x  1 dan  staff  556 Aug 14 15:39 rotate_logs.sh