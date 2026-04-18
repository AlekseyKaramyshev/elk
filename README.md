**Задание 1**

Вам необходимо поднять в докере и связать между собой:

elasticsearch (hot и warm ноды);

- logstash;
- kibana;
- filebeat.

Logstash следует сконфигурировать для приёма по tcp json-сообщений.

Filebeat следует сконфигурировать для отправки логов docker вашей системы в logstash.

В директории help находится манифест docker-compose и конфигурации filebeat/logstash для быстрого выполнения этого задания.

Результатом выполнения задания должны быть:

скриншот docker ps через 5 минут после старта всех контейнеров (их должно быть 5);
скриншот интерфейса kibana;

---

**Решение**

<img width="1835" height="223" alt="1" src="https://github.com/user-attachments/assets/6e1fad14-bd32-48d4-89fc-e74b823f5ff3" />

<img width="1736" height="731" alt="2" src="https://github.com/user-attachments/assets/89dc23de-74d5-4d5b-baad-4ba0e923d472" />

---

**Задание 2**

Перейдите в меню создания index-patterns в kibana и создайте несколько index-patterns из имеющихся.

Перейдите в меню просмотра логов в kibana (Discover) и самостоятельно изучите, как отображаются логи и как производить поиск по логам.

В манифесте директории help также приведенно dummy-приложение, которое генерирует рандомные события в stdout-контейнера. Эти логи должны порождать индекс logstash-* в elasticsearch. Если этого индекса нет — воспользуйтесь советами и источниками из раздела «Дополнительные ссылки» этого задания.

---

**Решение**


<img width="1736" height="731" alt="3" src="https://github.com/user-attachments/assets/0409b571-7104-4563-ba3f-9d7c2851136b" />

<img width="1675" height="724" alt="4" src="https://github.com/user-attachments/assets/a0a952ad-04cf-4163-a51e-b0f42f984972" />

---

**Доработка ( скриншот логов )**

<img width="1726" height="960" alt="5" src="https://github.com/user-attachments/assets/440fd302-6428-4e50-892a-c3a2a9394298" />
