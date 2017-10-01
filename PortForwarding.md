## Port forwarding для virtual box

Заходим в "сетевые настройки" в настройках виртуальной машины  
<img width="500" src="https://3.downloader.disk.yandex.ru/disk/8d35b13ec06b1eb1833af5943a63e0cbbaf4b531868e16a90bda78d2dbc54226/59d14e77/mgRxZTTX2gzFficD5j0_t6W7ZsG3DedU6uBoMszq17IIOZXaSNYQRZxeTTLnkGAPDk3qCoF9ofo-eutaqan6oA%3D%3D?uid=0&filename=1.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&fsize=404748&hid=98ccbe33747121a69f99a3251d57702d&media_type=image&tknv=v2&etag=6191d1957b056872ea0b498dc91be962">

И выбираем "Port Forwarding"  
Там заполняем следующим образом:  
<img width="500" src="https://4.downloader.disk.yandex.ru/disk/a091c6d9896defd90049e356ee1d5ff4461deb3524348f01c0ff9d4da357ecaf/59d14e92/mgRxZTTX2gzFficD5j0_t0rnJtwvvi9KAGE9b-ySwC08ygzY-LE2u6Qt1iasNBCbQWAe_7yVWfPufhz5A8RkeQ%3D%3D?uid=0&filename=2.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&fsize=185124&hid=f556c921c89146f583183668b994521e&media_type=image&tknv=v2&etag=5dfc41fe52121fba98aaa00fee4f4655">

После этого виртуальная машина, если на ней стоит openssh-server  
становится доступна по ssh на адрес 127.0.0.1:2215 `ssh -p2215 127.0.0.1`


### <p align="right"> Автор: [Дмитрий Молчанов](https://park.mail.ru/profile/d.molchanov/), 01.10.2017 </p>