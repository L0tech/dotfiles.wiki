Нам понадобится ссылка общего доступа на Google Диск. Пример ссылки общего доступа на Google Диск: `https://drive.google.com/file/d/13oki4nUEp3z_6Sl4NovhldB90HZ1w1c-/view?usp=sharing`

- Найдите `FILEID` в ссылке выше. `FILEID = 13oki4nUEp3z_6Sl4NovhldB90HZ1w1c-`
- Найдите `FILENAME` в ссылке выше. `FILENAME = Linemod_and_Occlusion.zip`

Замените FILEID и FILENAME в приведенной ниже команде:

`wget --load-cookies /tmp/cookies.txt "https://docs.google.com/uc?export=download&confirm=$(wget --quiet --save-cookies /tmp/cookies.txt --keep-session-cookies --no-check-certificate 'https://docs.google.com/uc?export=download&id=FILEID' -O- | sed -rn 's/.*confirm=([0-9A-Za-z_]+).*/\1\n/p')&id=FILEID" -O FILENAME && rm -rf /tmp/cookies.txt`

После замены `FILEID` и `FILENAME`команда будет выглядеть так:

`wget --load-cookies /tmp/cookies.txt "https://docs.google.com/uc?export=download&confirm=$(wget --quiet --save-cookies /tmp/cookies.txt --keep-session-cookies --no-check-certificate 'https://docs.google.com/uc?export=download&id=13oki4nUEp3z_6Sl4NovhldB90HZ1w1c-' -O- | sed -rn 's/.*confirm=([0-9A-Za-z_]+).*/\1\n/p')&id=13oki4nUEp3z_6Sl4NovhldB90HZ1w1c-" -O Linemod_and_Occlusion.zip && rm -rf /tmp/cookies.txt`