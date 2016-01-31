"Stop speedup" 

停止加速，在脚本被停止时显示。

"Quit"

完成停止操作后显示。

"Thunder FastNiao not enabled, exit."

迅雷快鸟未被启用，请在 LUCI 下设置启用或是修改 /etc/config/fastdick 里 enabled 的值为1.

"Username and Password should not be empty, exit."

用户名或密码为空。

"Generating passwd md5" 

生成密码 MD5 值时显示。

"md5sum doesn't work, exit."

表示你的路由器上没有 md5sum 这个命令，无法继续运行，退出。

"md5sum should be 32 chars, exit."

表示生成的 MD5 值不是32位的，即 MD5 机制工作不正常，退出。

"Login Failed, dump response json and exit"

登录失败，并在下一行显示服务器返回的 json，请将该 json 汇总到 issues 里面以便解决问题。

"Login Failed, sessionID should be 32 chars, dump response json and exit"

登录失败，返回 sessionID 的位数不对，无法继续。

"Login Success" 

登陆成功。

"Sorry you are not a VIP, exit" 

登陆成功，但用户并无 VIP 身份，无法加速，故退出。

"You are a VIP, now preparing speedup"

VIP身份验证成功，准备加速。

"Fetching Server Info"

获取加速服务器信息。

"Fetching Server info failed, dump response json and exit" 

获取加速服务器信息失败，并在下一行显示服务器返回的 json，请将该 json 汇总到 issues 里面以便解决问题。

"Sorry Your network doesn't support speedup, Aborting" 

用户所在网络不支持加速，退出。

"Speedup success" 

加速成功。

"Speedup failed, dump response json and exit" 

加速失败，并在下一行显示服务器返回的 json，请将该 json 汇总到 issues 里面以便解决问题。

"Re-speedup success" 

每隔半小时的重新加速成功。

"Re-speedup failed, dump response json, dump response json and exit" 

每隔半小时的重新加速失败，并在下一行显示服务器返回的 json，请将该 json 汇总到 issues 里面以便解决问题。

Keepalive-"$loop"-success

每隔5分钟的心跳通信成功。

"Keepalive failed, dump response json, dump response json and exit" 

每隔5分钟的心跳通信失败，并在下一行显示服务器返回的 json，请将该 json 汇总到 issues 里面以便解决问题。

