Все идентификаторы суррогатные, чтобы пользователь мог спокойно менять все названия не нарушая ссылочную целостность. Все выводимые в интерфейс тексты задаются как словарь `язык-текст`. Отношения двусторонние одного из 3 топологических типов: `1:1`, `1:M`, `M:M`. Если не задано название сущности (или их набора) в отношении, то используется собственно название сущности.

# Sample of PiterJS domain

```tree
		entity *
			ppp *
				name * ru \Площадка
				color \green
				attribute *
					tt *
						name * ru \Название
						type \text
					aa *
						name * ru \Адрес
						type \text
			mmm *
				name * ru \Митап
				color \red
				attribute *
					nn *
						name * ru \Номер
						type \text
					rr *
						name * ru \Трансляция
						type \text
			uuu *
				name * ru \Персона
				color \blue
				attribute *
					ee *
						name * ru \Имя
						type \text
					ii *
						name * ru \Почта
						type \text
			ddd *
				name * ru \Выступление
				color \magenta
				attribute *
					tt *
						name * ru \Название
						type \text
					dd *
						name * ru \Описание
						type \text
					uu *
						name * ru \Длительность
						type \duration
						unit \minute
		relation *
			111 *
				topo \1:M
				source \ppp
				target \mmm
				target_name * ru \Митапы
			222 *
				topo \1:M
				source \mmm
				target \ddd
				target_name * ru \Выступления
			333 *
				topo \M:M
				source \mmm
				target \uuu
				source_name * ru \Ведущий митапов
				target_name * ru \Ведущие
			444 *
				topo \M:M
				source \ddd
				target \uuu
				source_name * ru \Выступления
				target_name * ru \Докладчики
```