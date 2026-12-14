# Consumer

## Consumer group

``` plantuml

@startuml
left to right direction

skinparam backgroundColor white
skinparam componentStyle rectangle
skinparam packageStyle rectangle
skinparam shadowing false

skinparam package {
    BorderColor #555555
    BorderStyle dashed
    BackgroundColor #F8F8F8
}

skinparam component {
    BackgroundColor #E8F0FE
    BorderColor #4169A1
}

skinparam database {
    BackgroundColor #FFF2CC
    BorderColor #C49A35
}

' Kafka Topic
database "Kafka Topic\nbank_account" as Topic

' Consumer Group 1
package "Consumer Group 1\nID: accounts-group" as CG1 {

    component "Экземпляр 1\nAccounts Service" as A1

    component "Экземпляр 2\nAccounts Service" as A2
}

' Consumer Group 2
package "Consumer Group 2\nID: notifications-group" as CG2 {

    component "Экземпляр 1\nNotifications Service" as N1

    component "Экземпляр 2\nNotifications Service" as N2
}

' Взаимодействие Consumer Group 1 с Kafka
A1 -[#blue]-> Topic : 1. Poll — запрос сообщений
Topic -[#green]-> A1 : 2. Получение сообщений

A2 -[#blue]-> Topic : Poll
Topic -[#green]-> A2 : Получение сообщений

' Взаимодействие Consumer Group 2 с Kafka
N1 -[#blue]-> Topic : 1. Poll — запрос сообщений
Topic -[#green]-> N1 : 2. Получение сообщений

N2 -[#blue]-> Topic : Poll
Topic -[#green]-> N2 : Получение сообщений

note bottom of CG1
  Одна Consumer Group ID
  для обоих экземпляров сервиса.

  Сообщения распределяются
  между экземплярами группы
  в зависимости от партиций.
end note

note bottom of CG2
  Независимая Consumer Group.

  Получает собственную копию
  потока сообщений из Topic.
end note

note bottom of Topic
  Обе Consumer Group
  независимо читают один Topic.
end note

legend bottom
  <font color=blue>Синий</font> — запрос сообщений (Poll)
  <font color=green>Зелёный</font> — получение сообщений
endlegend

@enduml
```