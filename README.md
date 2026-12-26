# TLS_RSA_WITH_AES_256_CBC_SHA256-0x3d-
detail in TLS_RSA_WITH_AES_256_CBC_SHA256(0x3d) 

TLS_RSA_WITH_AES_256_CBC_SHA256(0x3d)，是tls1.2里面的其中一个cypher suite。本产品详细介绍了TLS_RSA_WITH_AES_256_CBC_SHA256(0x3d)的运作流程，涉及的主要packet，各种secret和block key的生成过程，以及最终的application data 是如何加密和解密的。

郑重声明，本产品的内容仅作学习用途。

目录：

1.tls1.2流程概述

2.tls1.2如何获取pre_master_secret

3.tls1.2如何计算master secret

4.tls1.2如何生成key block

5.tls1.2如何生成客户端 encrypted message

6.tls1.2如何生成服务器端 encrypted message

7.tls1.2如何加密 application data

8.tls1.2如何解密 application data

9.附录1_PRF_handler_256的计算概述

10.附录2_aes256_encrypt的计算概述

11.附录3_aes256_decrypt的计算概述

12.附录4_aes256_cbc_encrypt的计算概述

13.附录5_aes256_cbc_decrypt的计算概述

14.附录6_sha_256的计算概述

15.附录7_HMAC_SHA256计算概述

16.附录8_rsa2048的计算概述

详细请参考  ：https://vallenmartin.gumroad.com/l/vktiw41
