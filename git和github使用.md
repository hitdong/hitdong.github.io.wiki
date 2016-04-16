##搭建github   
1. 创建Github账号，https://github.com  
2. Linux创建SSH密钥：  
   ssh-keygen  ##一直默认就可以了    
3. 将公钥加入到Github账户信息Account Settings->SSH Key  
拷贝id_rsa.pub内容到SSH Key  

4. 代理设置    
`vim ~/.ssh/config`  
`Host github.com *.github.com`  
`ProxyCommand connect -H http://wwwgate.ti.com:80 %h %p   #设置代理`  
`IdentityFile ~/.ssh/id_rsa`  
`User git`  

5. 测试验证是否成功。    
ssh -T git@github.com    
Hi someone! You've successfully authenticated, but GitHub does not provide shell access.    

## 同步github到本地
6. 同步github到本地  
`git clone git@github.com:hitdong/hitdong.github.io.git`  

7. 同步wiki到本地  
`git clone git@github.com:hitdong/hitdong.github.io.wiki.git wiki`  

8. 获取到本地但不合并  
`git fetch git@github.com:hitdong/hitdong.github.io.wiki.git wiki`  

9. 提交到远程
`git push -u origin master'