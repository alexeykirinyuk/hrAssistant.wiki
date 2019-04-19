# Domain Models

### Form - Анкета

| Название    | Тип        | Валидация                       | Описание                          | Пример           |
|-------------|------------|---------------------------------|-----------------------------------|------------------|
| id          | long       | уникальность                    | уникальный идентификатор          |                  |
| positionId  | long       | уникальность position + version | id должности                      |                  |
| position    | Position   |                                 | должность                         |                  |
| version     | string     | уникальность code + version.    | версия                            | v1.1             |
| description | string     | not null/not empty              | заголовок                         | desc             |
| questions   | Question[] | not empty                       | список вопросов                   |                  |
| isSubmitted | boolean    | false/true                      | подтверждена ли Анкета, Если isSubmitted = true, то изменять анкету нельзя, только создавать | false

### Vacancy (Position)

| Название    | Тип        |
|-------------|------------|
| id          | long       |
| title       | string     |
| teamId      | long       |
| team        | Team       |

### Team

| Название    | Тип        |
|-------------|------------|
| id          | long       |
| title       | string     |
| teamLeadUsername  | long       |
| teamLead    | User       |

### User

| Название    | Тип          |
|-------------|--------------|
| username    | string (key) |
| firstName   | string       |
| lastName    | string       |
| role        | Role         |
| password    | Role         |

### Role

* HR - может сабмитить Form
* Team Lead - может создавать/валидировать Form

### Question

| Название    | Тип        | Валидация                       | Описание                          | Пример           |
|-------------|------------|---------------------------------|-----------------------------------|------------------|
| id          | long       | уникальность                    | уникальный идентфикатор           |                  |
| formId      | string     |                                 | id  формы                         |                  |
| form        | Form       |                                 | форма                             |                  |
| title       | string     | Not null/Not Empty              | заголовок                         | "2 + 1"          |
| description | string     | Not null/Not Empty              | заголовок                         | "2 + 1"          |
| orderIndex  | integer    | >= 1                            | заголовок                         | 1                |

### InputQuestion extends Question

| Название       | Тип        | Валидация                       | Описание                          | Пример           |
|----------------|------------|---------------------------------|-----------------------------------|------------------|
| correctAnswer  | string     | not null                        | правильный ответ                  | 3                |

### SingleOptionQuestion extends Question

| Название         | Тип        | Валидация                       | Описание                          | Пример           |
|------------------|------------|---------------------------------|-----------------------------------|------------------|
| Options          | Option[]   | not null/not empty              | варианты ответов                  |                  |
| correctAnswerId  | long       | not null                        | уникальный идентификатор правильного ответа |        | 
| correctAnswer    | Option     |                                 | правильный ответ                  | 3                |

### MultipleOptionQuestion extends Question

| Название         | Тип        | Валидация                       | Описание                          | Пример           |
|------------------|------------|---------------------------------|-----------------------------------|------------------|
| Options          | Option[]   | not null/not empty              | варианты ответов                  |                  |
| correctAnswers   | Option[]   |                                 | правильные ответы                 |                  |

### Candidate

| Название         | Тип        | Валидация                       | Описание                          |
|------------------|------------|---------------------------------|-----------------------------------|
| token            | string     |                                 | уникальный идентификатор человека |
| firstName        | string     |      not null not empty         | имя                               |
| lastName         | string     |      not null not empty         | фамилия                           |
| email            | string     |       email nnne                | почта                             |
| phone            | string     |       phone nnne                | телефон                           |
| formSagaId       | long       |                                 |                                   |
| formSaga         | FormSaga   |                                 |                                   |


### FormSaga

| Название         | Тип            | Валидация                       | Описание                          |
|------------------|----------------|---------------------------------|-----------------------------------|
| id               | long           |                                 |                                   |
| formId           | long           |                                 | идентификатор формы               |
| candidateToken   | string         |                                 | идентификатор кандидата           |
| questionSagas    | QuestionSaga[] |                                 | список ответов                    |
| grade            | long           | 0 <= x <= 10                    | оценка                            |

### QuestionSaga (abstract)

| Название                | Тип              | Валидация                       |
|-------------------------|------------------|---------------------------------|
| id                      | long             |                                 |
| formSagaId              | long             |                                 |
| formSaga                | FormSaga         |                                 |
| questionId              | long             |                                 |
| Question                | Question         |                                 |
| QuestionSagaStatus      | enum             |                                 |
| Result                  | bool (nullable)  |                                 |

### QuestionSagaStatus (enum)

* NotSumbitted
* Submitted
* Calculated

### InputQuestionSaga extends QuestionSaga

| Название       | Тип        | Валидация                       |
|----------------|------------|---------------------------------|
| answer         | string     |                                 |

### SingleOptionQuestionSaga extends QuestionSaga

| Название         | Тип        | Валидация                       | Описание                          |
|------------------|------------|---------------------------------|-----------------------------------|
| answerId         | long       | not null                        | идентификатор ответа              |
| answer           | Option     |                                 | правильный ответ                  |

### MultipleOptionQuestionSaga extends QuestionSaga

| Название         | Тип        | Валидация                       | Описание                          | Пример           |
|------------------|------------|---------------------------------|-----------------------------------|------------------|
| answers          | Option[]   |                                 | ответы                            |                  |

### Странички

* Редактирование пользователей (HR)

| Username | Display Name | Role |

** Создать пользователя
** Редактировать пользователя

* Редактирование комманд (HR)
** Создать/Удалить/Редатировать

* Редактирование вакансий (HR)
** Создать/Редактировать вакансию

* Редактирование форм (HR, Team Lead)
** Создать/Редактировать

* Просмотр кандидатов
| Full Name |  | 
