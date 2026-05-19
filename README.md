Titanic Survival Prediction

Проект по предсказанию выживаемости пассажиров Титаника на основе данных Kaggle.

В проекте выполнены:

- анализ данных (EDA)
- обработка пропусков
- feature engineering
- обучение и сравнение нескольких ML-моделей
- подбор гиперпараметров с помощью GridSearchCV
- ансамблирование моделей (VotingClassifier)

Используемые технологии:

- Python
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn

Реализованные признаки:

- Title из имени пассажира
- FamilySize и IsAlone
- Deck из Cabin
- AgeGroup
- Fare_per_person
- Fare_log
- Age_x_Pclass

Обученные модели:

- Logistic Regression
- SVM
- KNN
- Random Forest
- Gradient Boosting
- Voting Ensemble

Результаты Kaggle (Public Leaderboard):

- RandomForest — 0.78947
- LogReg — 0.78229
- Voting — 0.77990
- GradientBoosting — 0.77033
- SVM — 0.76315
- KNN — 0.75837

Лучший результат показала модель Random Forest.

В ходе работы было замечено, что результаты cross-validation оказались выше результатов на Kaggle leaderboard, что указывает на оптимистичную оценку качества на небольшом датасете.