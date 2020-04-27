```tree
hyoo_api_model
	descr \Общие свойства всех моделей
	inherit OTriggered
	field
		created
			descr \Время создания модели
			example \2020-01-01T10:20:30.000Z
			type iso8601
		changed
			descr \Время изменения модели
			example \2020-01-02T10:20:30.000Z
			type iso8601

hyoo_api_entity
	descr \Бизнес сущности, управляемые пользователем
	inherit hyoo_api_entity
	field
		id
			descr \Уникальный человекопонятный идентификатор
			example \person=jin
			key unique
			type text
		name
			descr \Человекопонятное название
			example \Автор данной спецификации
			key lucene
			type text

hyoo_api_person
	descr \Живой пользователь сервиса
	inherit hyoo_api_entity
	field
		avatar
			descr \Ссылки на аватары
			type list hyoo_api_image
		mail
			descr \Привязанные имейлы
			type set hyoo_api_mail
		phone
			descr \Привязанные телефонные номера
			type set hyoo_api_phone
		social
			descr \Привязанная социальная сеть
			type set hyoo_api_social
		token
			descr \Выданные авторизационные токены
			type set hyoo_api_token
		refer_to
			descr \Пользователи, кторые пригласили этого в систему
			type set hyoo_api_person
		refer_from
			descr \Поользователи, которых этот пригласил в систему
			type set hyoo_api_person
		notification
			descr \Непрочитанные уведомления
			type set hyoo_api_notification
		team
			descr \Группы, в которых пользователь состоит
			type set hyoo_api_team

hyoo_api_team
	inherit hyoo_api_entity
	desec \Группа пользователей
	field
		member
			descr \Пользователи, входящие в группу
			type set hyoo_api_person

hyoo_api_mail
	descr \Электронная почта
	inherit hyoo_api_model
	field
		value
			descr \Адресс почты
			key unique
			type text
		confirmation
			descr \Код подтверждения
			type text
		person
			descr \Привязанный пользователь
			type link hyoo_api_person

hyoo_api_phone
	desec \Номер телефона
	inherit hyoo_api_model
	field
		value
			descr \Значение номера
			key unique
			type text
		confirmation
			descr \Код подтверждения
			type text
		person
			descr \Привязанный пользователь
			type link hyoo_api_person

hyoo_api_social
	inherit hyoo_api_model
	desec \Информаця о пользователе, полученная из социальной сети
	field
		identity
			descr \
			key unique
			type text
		profile
			descr \
			type uri
		phone
			descr \
			type text
		country
			descr \
			type text
		city
			descr \
			type text
		mail
			descr \
			type text
		provider
			descr \
			type text
		photo
			descr \
			type uri
		name_first
			descr \
			type text
		name_last
			descr \
			type text
		name_nick
			descr \
			type text
		birthday
			descr \
			type iso8601
		sex
			descr \
			type variant
				\male
				\female
		person
			descr \
			type link hyoo_api_person

hyoo_api_token
	inherit hyoo_api_model
	desec \Аутентификационный токен
	field
		value
			descr \
			key unique
			type string
		description
			descr \
			type string
		expires
			descr \
			type string
		device_id
			descr \
			type text
		person
			descr \
			type link hyoo_api_person
		application
			descr \
			type set hyoo_api_application

hyoo_api_application
	inherit hyoo_api_model
	desec \Зарегистрированное клиентское приложение
	field
		push_service
			descr \
			type variant
				\apn
				\gcm
				\c2dm
				\wns
		private_key
			descr \
			type text
		certificate
			descr \
			type text
		token
			descr \
			type set hyoo_api_token

hyoo_api_message
	inherit hyoo_api_model
	desec \Сообщение одного пользователя другому
	field
		value
			descr \
			type text
		from
			descr \
			type link hyoo_api_person
		to
			descr \
			type link hyoo_api_person

hyoo_api_image
	inherit hyoo_api_model
	desec \Мета информация о фотографии
	field
		small
			descr \
			type string
		big
			descr \
			type string
		width
			descr \
			type integer
		height
			descr \
			type integer
		person
			descr \
			type link hyoo_api_model

hyoo_api_notification
	inherit hyoo_api_model
	desec \Уведомление с гарантированной доставкой
	field
		status
			descr \
			variant
				\pending
				\sent
				\read
		kind
			descr \
			type text
		message
			descr \
			type text
		start
			descr \
			type iso8601
		link
			descr \
			type uri
		sender
			descr \
			type uri
		recipient
			descr \
			type link hyoo_api_person
```