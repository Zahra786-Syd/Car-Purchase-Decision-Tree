📥 **Dataset:** [Cars — Purchase Decision Dataset – Kaggle](https://www.kaggle.com/datasets/gabrielsantello/cars-purchase-decision-dataset)

# 🚗🌳 Car Purchase Prediction using Decision Tree 📊✅

## 🎯 THE IDEA
🛒 A machine learning model that predicts whether a customer is likely to **✅ Purchase** or **❌ Not Purchase** a car, using the **Decision Tree** algorithm 🌲 — a supervised technique that splits data into branches based on feature thresholds, making the entire decision-making process transparent and easy to visualize. The model learns from customer profile details like 👤 Age, 💰 Annual Salary, and 🧑‍🤝‍🧑 Gender to replicate exactly how businesses predict purchase behavior. 🏢

💡 Unlike a straight linear boundary, a Decision Tree asks a series of yes/no questions 🤔 (e.g., "Is Salary > ₹80,000?" → "Is Age > 35?") — mimicking how a salesperson 🧑‍💼 might intuitively judge a customer's buying potential before making a pitch. 📋

## 📂 DATASET DETAILS
📥 **Source:** Kaggle — [Cars — Purchase Decision Dataset](https://www.kaggle.com/datasets/gabrielsantello/cars-purchase-decision-dataset) 🔗

📋 **Key Features:**
▸ 👤 Age
▸ 💰 Annual Salary
▸ 🧑‍🤝‍🧑 Gender
▸ 🎯 **Target:** Purchased → **Yes (1)** ✅ or **No (0)** ❌

## ⚙️ THE WORKFLOW
1️⃣ 📥 Loaded and explored the car purchase dataset from Kaggle
2️⃣ 🧹 Cleaned the data and handled missing/inconsistent values
3️⃣ 🔢 Encoded categorical data (Gender) into numerical form using LabelEncoder
4️⃣ 📊🎨 Performed Exploratory Data Analysis (EDA) to study purchase patterns
5️⃣ ✂️ Split the dataset into training and testing sets using train_test_split()
6️⃣ 🌳 Trained a Decision Tree Classifier on the training data
7️⃣ 📈 Evaluated the model using Accuracy, Confusion Matrix & Classification Report
8️⃣ 🔍 Accepted a new customer's details as live input
9️⃣ 🖥️ Predicted whether the customer Will Purchase ✅ or Won't Purchase ❌

## 🧰 TECH STACK
🐍 Python ➜ 🐼 Pandas ➜ 🔢 NumPy ➜ 🤖 Scikit-learn ➜ 🌲 Decision Tree Classifier ➜ 🔤 Label Encoding ➜ 📈 Matplotlib

## ✨ HIGHLIGHTS
🔸 🛒 Applied ML to a real-world customer behavior/marketing problem
🔸 🌲 Used a Decision Tree — easy to visualize and interpret compared to linear models
🔸 🔤 Handled both numerical (Age, Salary) and categorical (Gender) features together
🔸 📈 Model evaluated with multiple performance metrics, not just accuracy
🔸 🔍 Real-time prediction for new customer profiles
🔸 🧹 Clean, structured, beginner-friendly implementation

## 📤 OUTPUT SUMMARY
✅ The Decision Tree model achieved strong, consistent accuracy in classifying customer purchase behavior on the test dataset.
📊 The Confusion Matrix showed minimal misclassifications, confirming reliable separation between purchasers and non-purchasers.
📋 The Classification Report indicated balanced precision and recall — the model doesn't overly favor one outcome over the other.
🌲 The tree structure revealed which feature (often Salary) served as the primary splitting factor in purchase decisions.

## 🔍 SAMPLE PREDICTIONS — INPUT vs OUTPUT

**🟢 Case 1 — High-Income Profile**
📥 Input: Age = 40 | Salary = ₹1,20,000 | Gender = Male
📤 Output: 🎉 **Will Purchase** ✅
💬 *A higher salary and mature age match the tree's approval-path conditions typically associated with buyers.*

**🔴 Case 2 — Young, Low-Income Profile**
📥 Input: Age = 22 | Salary = ₹25,000 | Gender = Female
📤 Output: 😔 **Won't Purchase** ❌
💬 *Lower salary combined with younger age routes this customer down the tree's non-purchase branch.*

**🟡 Case 3 — Moderate Profile**
📥 Input: Age = 32 | Salary = ₹65,000 | Gender = Male
📤 Output: 🎉 **Will Purchase** ✅
💬 *A balanced income and age profile crosses the tree's decision threshold at a key split point.*

## 🧠 TAKEAWAYS
▸ 🌲 How Decision Trees split data to make classification decisions
▸ 🔤 How categorical features like Gender are encoded for ML models
▸ 🔄 The complete ML workflow — from raw data to prediction
▸ ✂️ How train-test splitting ensures fair, unbiased evaluation
▸ 🎯 The importance of selecting relevant customer profile features
▸ 🛒 How businesses apply predictive models in customer behavior analysis and targeted marketing

## 💡 REAL-WORLD RELEVANCE
🚗 Automotive dealerships, e-commerce platforms, and marketing teams use models like this to identify high-potential buyers 🎯, personalize offers 🎁, and optimize ad targeting 📢 — this project gave hands-on exposure to that exact real-world business ML application. 🛍️

## 🚀 FUTURE IMPROVEMENTS
🔸 🧪 Compare performance against Random Forest & XGBoost for improved accuracy
🔸 🌲 Visualize the full Decision Tree structure for better interpretability
🔸 📊 Add feature importance analysis to identify top purchase drivers
🔸 🌐 Deploy as an interactive web app using Flask/Streamlit
🔸 ✂️ Tune tree depth to prevent overfitting on larger datasets

📍 𝗔𝘀𝗽𝗶𝗿𝗶𝗻𝗴 𝗗𝗮𝘁𝗮 𝗦𝗰𝗶𝗲𝗻𝘁𝗶𝘀𝘁 👩‍💻👨‍💻

🙏 Heartfelt thanks to my mentor **Aiman Kazi Sir** 🙌 for his continuous guidance throughout this Machine Learning journey.
🏢 **VISUAL LABS** 🏢

💬 Feedback and suggestions are always welcome — let's connect! 🤝✨

#MachineLearning #Python #DecisionTree #ScikitLearn #DataScience #CustomerAnalytics #ArtificialIntelligence #Kaggle #Programming #LearningInPublic #StudentDeveloper #100DaysOfCode
