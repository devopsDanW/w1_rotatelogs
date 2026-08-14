1. restore broken syntax
`bash -n rotate_logs.sh`
line break

2. unsafe file iteration
`shellcheck`

# for f in $(ls $log_dir/*.log); do
for f in "$log_dir"/*.log; do
让bash自己做 glob

3. unquoted variables
`shellcheck`
word splitting, add quotation marks

4. broken counting logic
`bash -x`
initialize variable, count $(())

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
发现euo问题整个脚本立刻退出

7. permissions 644->755
`ls -l rotate_logs.sh`
chmod +x / 755