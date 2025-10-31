from pyspark.sql import SparkSession
from pyspark.sql.functions import col, avg

# Step 1: Create Spark session
spark = SparkSession.builder \
    .appName("Simple PySpark Example") \
    .getOrCreate()

# Step 2: Create sample data
data = [
    ("Anand", "Math", 70),
    ("Anand", "Science", 50),
    ("Mahesh", "Math", 90),
    ("Mahesh", "Science", 80),
    ("Ravi", "Math", 60)
]

columns = ["Name", "Subject", "Marks"]

# Step 3: Create DataFrame
df = spark.createDataFrame(data, columns)

# Step 4: Filter records (marks > 60)
filtered_df = df.filter(col("Marks") > 60)

# Step 5: Group by Name and find average marks
avg_marks_df = filtered_df.groupBy("Name").agg(avg("Marks").alias("Average_Marks"))

# Step 6: Show results
avg_marks_df.show()

