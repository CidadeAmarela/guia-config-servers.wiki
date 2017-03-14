Comando simples para criar pendrive de 2Gb: `sudo -H mkusb ubuntu-16.04-desktop-i386.iso` ou acrescentando opção `p` no final para persistente.  Para [conferir o iso veja aqui](http://samboh.blogs.dsv.su.se/2016/11/21/how-to-verify-your-ubuntu-16-04-1-download-the-easy-way/) ... para opções, no caso de instalação padrão usar "cloning", no caso de live-pendrive usar `l` e live persistente usar `p`.


----

## Passo-a-passo
As instruções foram transcritas de [ubuntu.com/community/mkusb/install para v14LTS ou mais](https://help.ubuntu.com/community/mkusb/install-to-ubuntu-14.04.1). Além do pacote `mkusb` precisa do `usb-pack-efi` para o modo persistente, e do `mkusb-nox` para "command line without graphics" (preferir graphic!).

```sh
# na sua máquina (ex. desktop)
# sudo add-apt-repository universe  # somente para "standard Ubuntu" (em geral já está la)
sudo add-apt-repository ppa:mkusb/ppa  # e tecle Enter
sudo apt-get update # aguarde antes do proximo comando
sudo apt-get install mkusb mkusb-nox usb-pack-efi  # aguarde ... 
mkusb --version  # tudo ok? siga.

wget -c http://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/debian-live-8.7.1-amd64-standard.iso
wget -c http://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/SHA512SUMS
sha256sum -c SHA256SUMS 2>&1 | grep -Ei 'OK|SUCESSO'  # precisa mostrar "debian-live-8.7.1-amd64-standard.iso: OK" 

mkusb  # use "d" e no final aponte para seu iso

```

Comentário final:
* But a live-only or persistent live system can be damaged by such general updates & upgrades. Instead it is recommended to keep most program packages as they are... = Uma fez feitas as instalações, não atualizar mais. O melhor é reinstalar tudo denovo o dia que realmente precisar.
* Para trabalhos básicos basta o live, "Most of the time it is enough with a live only USB pendrive and only a waste of effort to create a persistent live system".

## Lembretes e "o que fazer"

Foram tomadas decisões acima, mas permanecem dúvidas, a comunidade precisa esclarecer com mais clareza.

* a distribuição que interessa é dita "STABLE" mas quando chego na listagem de imagem ISO não tem nada escrito "stable"... 

* o pacote ISO que desejo é um simples "Debian for USB", que vai rodar no USB, o mais simples e padrão possível... Qual o nome dele?? [Tem dezenas ali!](http://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/) E quanto à citada "hamradio" de por ex. `debian-live-8.5.0-amd64-hamradio.iso`?

* as páginas mais confiáveis são aquelas escritas em inglês, mas agora o portal Debian só me manda para as páginas em português... 


# OLD

... em construção ... Projeto **HalfTails**.. See also repo and reliable Debian Stable distributions of "live ISO",

* https://bits.debian.org/tag/tails.html
* https://www.debian.org/blends/hamradio/about
* ... 


----

Ver http://phillw.net/isos/linux-tools/mkusb/mkUSB-quick-start-manual.pdf

e outros tutoriais sobre uso do mkUSB e instalação persistente.

Pode-se testar com Debian Stable Live Hybrid ou com XUBUNTU.

PS: sobre uso do unetbootin, talvez esteja sendo abandonado a favor do mkUSB, ver indício nesse aviso [Do NOT use unetbootin for Debian CD images](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=775689)... A própria distribuição UBUNTU já assumiu responsabilidade pelo mkUSB, o que o torna mais confiável.


-----

Depois de testar, criar git e atualizar http://unix.stackexchange.com/q/321152/130402

-----

Projeto HalfTails: pendrive similar ao Tails, construído a partir do Debian Stable, com apt-get do mesmo firefox, etc. mas sem uso do Tor.  O objetivo é justamente é ter uma conexão rápida e não se destacar na rede.