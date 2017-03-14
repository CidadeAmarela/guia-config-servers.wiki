Comando simples para criar pendrive de 2Gb: `sudo -H mkusb ubuntu-16.04-desktop-i386.iso` ou acrescentando opção `p` no final para persistente.  Para [conferir o iso veja aqui](http://samboh.blogs.dsv.su.se/2016/11/21/how-to-verify-your-ubuntu-16-04-1-download-the-easy-way/) ... para opções, no caso de instalação padrão usar "cloning", no caso de live-pendrive usar `l` e live persistente usar `p`.


----

## Passo-a-passo
As instruções foram transcritas de [ubuntu.com/community/mkusb/install para v14LTS ou mais](https://help.ubuntu.com/community/mkusb/install-to-ubuntu-14.04.1). Além do pacote `mkusb` precisa do `usb-pack-efi` para o modo persistente, e do `mkusb-nox` para "command line without graphics" (preferir graphic!).

```sh
# sudo add-apt-repository universe  # only for standard Ubuntu
sudo add-apt-repository ppa:mkusb/ppa  # and press Enter
sudo apt-get update
sudo apt-get install mkusb mkusb-nox usb-pack-efi
```


#OLD



... em construção ... Projeto **HalfTails**

----

Ver http://phillw.net/isos/linux-tools/mkusb/mkUSB-quick-start-manual.pdf

e outros tutoriais sobre uso do mkUSB e instalação persistente.

Pode-se testar com Debian Stable Live Hybrid ou com XUBUNTU.

PS: sobre uso do unetbootin, talvez esteja sendo abandonado a favor do mkUSB, ver indício nesse aviso [Do NOT use unetbootin for Debian CD images](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=775689)... A própria distribuição UBUNTU já assumiu responsabilidade pelo mkUSB, o que o torna mais confiável.


-----

Depois de testar, criar git e atualizar http://unix.stackexchange.com/q/321152/130402

-----

Projeto HalfTails: pendrive similar ao Tails, construído a partir do Debian Stable, com apt-get do mesmo firefox, etc. mas sem uso do Tor.  O objetivo é justamente é ter uma conexão rápida e não se destacar na rede.