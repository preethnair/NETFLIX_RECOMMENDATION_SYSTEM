🎬 Netflix Recommendation System using SVD : 
This project builds a Movie Recommendation System using the Netflix Prize Dataset and the Singular Value Decomposition (SVD) algorithm from the Surprise Machine Learning library. The goal of this project is to recommend movies to users based on their past ratings using Collaborative Filtering.

______________________________________________________________________________________________________________

📌 Project Overview : 
In this project we implement a Netflix-style recommender system that predicts how a user would rate unseen movies and recommends the best ones. These systems analyze user behavior and preferences to recommend relevant items.

______________________________________________________________________________________________________________

🧠 Algorithm Used :
Singular Value Decomposition (SVD) - SVD is a Matrix Factorization technique used in collaborative filtering.
It decomposes the user-movie rating matrix into three matrices:
A = U × S × Vᵀ

Where :
U	Represents user preferences
S	Represents importance of latent factors
Vᵀ	Represents movie characteristics

These matrices capture hidden relationships between users and movies. Users who like Action movies may also like Adventure movies, and the algorithm learns these hidden patterns.

______________________________________________________________________________________________________________

📂 Dataset : 
The dataset used in this project comes from the Netflix Prize dataset.

1️⃣ Ratings Dataset -> combined_data_1.txt
Contains : MovieID | CustomerID | Rating | Date

2️⃣ Movie Titles Dataset -> movie_titles.csv
Contains : Movie_ID | Year | Title

______________________________________________________________________________________________________________

📊 Dataset Statistics :

Total Movies	    4499
Total Customers   470,758
Total Ratings	    24M+
To reduce training time, the model is trained on 1,000,000 user–movie interactions.

______________________________________________________________________________________________________________

🧹 Data Preprocessing : 
Several preprocessing steps were performed:

1️⃣ Extract Movie IDs : Movie IDs were embedded in the Cust_ID column and were extracted using string processing.

2️⃣ Remove Movie Rows
Movie rows with Rating = NaN : These rows were removed after extracting the movie IDs.

3️⃣ Convert Data Types
Dataset memory usage was reduced by ~65% by converting columns to efficient data types:
Cust_ID → int32
Movie_ID → int16
Rating → int8

______________________________________________________________________________________________________________

🔎 Pre-Filtering : 
Low quality data was removed. Remove Movies with Too Few Ratings. 
Movies with very few ratings can produce biased recommendations. Therefore we removed movies below the 60th percentile of rating counts.
movie_bench = dataset_movie_summary['count'].quantile(0.6)
Result : 4499 movies → ~1800 movies retained

Users who rated very few movies may produce unreliable recommendations.Therefore we removed users below the 60th percentile of rating counts.
cust_bench = dataset_cust_summary['count'].quantile(0.6)
Result : 282,042 users removed

______________________________________________________________________________________________________________

⚙️ Model Building : 
The recommendation model was built using the Surprise library.

Libraries Used
NumPy | Pandas | Matplotlib | Seaborn | Surprise
Surprise requires data in the format : UserID | ItemID | Rating
data = Dataset.load_from_df(nef_data[['Cust_ID','Movie_ID','Rating']], reader)

______________________________________________________________________________________________________________

🔁 Hyperparameter Tuning : 

The SVD model parameters were optimized using GridSearchCV.

Parameters tuned:
- n_factors
- n_epochs
- lr_all
- reg_all

This helps improve model accuracy by finding the best parameter combination.

______________________________________________________________________________________________________________  

Model Persistence : 
pickle.dump(model)
Model Saving Section -> The trained model is saved using pickle so that the system can load the trained model instantly without retraining.

______________________________________________________________________________________________________________

🎯 Making Recommendations :
A random user is selected from the dataset.
User ID = 1331154

The model predicts ratings for all unseen movies.
Predicted ratings are stored in a column.
Movies are then sorted in descending order:

Top movies → Recommended to the user

______________________________________________________________________________________________________________

👨‍💻 Author

Preeth Nair

Machine Learning Enthusiast
Netflix Recommendation System Project
