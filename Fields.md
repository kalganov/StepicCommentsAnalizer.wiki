## Работа с полями

Добавлена возможность выбирать поля для парсинга

В опциональный параметр fields указывается файл, который содержит список из требуемых полей, каждое поле с новой строки.

Если файл с требуемыми полями не указан то выдается следующий список по умолчанию:

* id 
* user
* text
* time
* last_time 

## Перечень всех полей с описанием

* id (integer) - id комментария на степике
* parent (string) - id родительского комментария (под которым оставлен текущий) или null если такого нет
* user (string) - id юзера оставившего
* user_role (string) - роль юзера "student" или "teacher"
* time (datetime) - время когда оставлен комментарий
* last_time (datetime) - время последнего редактирования
* text (string) - текст комментария
* reply_count (integer) - количество комментов в треде под текущим
* is_deleted (boolean) - удален ли комментарий
* deleted_by (string) - кем удален, null если is_deleted = false
* deleted_at (datetime) - когда удален, null если is_deleted = false
* can_edit (string) - право на изменение с аккаунта на котором зарегистрирован ключ
* can_moderate (string) - право на изменение с аккаунта на котором зарегистрирован ключ (то же что и прошлое только комментарий не свой)
* can_delete (string) - право на удаление
* actions (string) - действия которые мы можем делать над комментарием
* * delete - удалить
* * pin- закрепить
* * report- пожаловаться
* * vote - поставить палец вверх
* * edit- изменить
* target (string) - id степа на котором этот комментарий оставлен
* replies (string) - id комментариев ответа на этот (тред текущего коммментария)
* subscriptions (string) - это данные о подписке на комментарии текущего юзера (от которого написаны комментарии), массив там потому что поле универсальное, у какого-то объекта может быть сразу много типов подписок на разные действия (из ответа stepic_support)
* is_pinned (boolean) - закреплен ли комментарий
* pinned_by (string) - кем закреплен, null если is_pinned = false 
* pinned_at (datetime) - когда закреплен, null если is_pinned = false 
* is_staff_replied (boolean) - есть ли ответ от команды курса
* is_reported (boolean) - пожаловались ли на этот комментарий
* attachments (JSON object) - приложения к комментарию
* thread (choice) = ['' or '1' or '2'],
* submission (string) - прикреплённое к комментарию решение
* edited_by (string) - изменен на, null если не изменяли
* edited_at (datetime) - когда изменен, null если не изменяли
* epic_count (integer) - количество лайков
* abuse_count (integer) - количество дизлайков
* vote (string) - кто ставил лайки
* translations (string) - перевод комментария на другие языки (есть далеко не у всех комментариев)

## Как доставать комментарий при помощи REST страницы stepic
1. https://stepik.org/api/docs/#!/lessons/Lesson_list - в поле course вводим id курса, в ответе находим интерисующий нас урок и смотрим на поле steps
2. https://stepik.org/api/docs/#!/comments/Comment_list - в поле target вводим интерисующий нас step