# Data-analysis-with-pandas
import matplotlib.pyplot as plt
import pandas as pd


def load_data(file_path):
    """Loads a CSV file into a Pandas DataFrame."""
    try:
        df = pd.read_csv(file_path)
        print(f" Dataset loaded successfully. Shape: {df.shape}")
        return df
    except FileNotFoundError:
        print(f" Error: The file at {file_path} was not found.")
        return None


def clean_data(df):
    """Performs data cleaning operations."""
    print("\n--- Cleaning Data ---")

    # 1. Drop exact duplicate rows
    initial_rows = len(df)
    df = df.drop_duplicates()
    print(f"Removed {initial_rows - len(df)} duplicate rows.")

    # 2. Handle missing values (Example: Fill numeric with median, text with placeholder)
    numeric_cols = df.select_dtypes(include=["number"]).columns
    df[numeric_cols] = df[numeric_cols].fillna(df[numeric_cols].median())

    categorical_cols = df.select_dtypes(include=["object"]).columns
    df[categorical_cols] = df[categorical_cols].fillna("Unknown")

    print("Missing values handled (Median for numbers, 'Unknown' for text).")
    return df


def analyze_data(df):
    """Performs filtering, grouping, and generates summary statistics."""
    print("\n--- Summary Statistics ---")
    print(df.describe(include="all"))

    print("\n--- Grouping & Insights ---")
    # TODO: Replace 'category_column' and 'numeric_column' with your actual column names
    if "category_column" in df.columns and "numeric_column" in df.columns:
        grouped_df = (
            df.groupby("category_column")["numeric_column"]
            .mean()
            .reset_index()
        )
        print("Average numeric value by category:")
        print(grouped_df)
        return grouped_df
    else:
        print("Please update column names in analyze_data() to see grouping.")
        return None


def generate_plots(grouped_df):
    """Generates and saves visual graphs."""
    if grouped_df is not None:
        print("\n--- Generating Graphs ---")
        plt.figure(figsize=(10, 6))

        # Create a bar plot
        plt.bar(grouped_df.iloc[:, 0], grouped_df.iloc[:, 1], color="skyblue")
        plt.title(f"{grouped_df.columns[1]} by {grouped_df.columns[0]}")
        plt.xlabel(grouped_df.columns[0])
        plt.ylabel(grouped_df.columns[1])
        plt.xticks(rotation=45)
        plt.tight_layout()

        # Save and show
        plt.savefig("insight_graph.png")
        print(" Saved graph as 'insight_graph.png'")
        plt.show()


# --- Main Execution Flow ---
if __name__ == "__main__":
    # TODO: Change this to your actual CSV file name
    csv_file = "your_dataset.csv"

    # Step 1: Load
    data = load_data(csv_file)

    if data is not None:
        # Step 2: Clean
        cleaned_data = clean_data(data)

        # Step 3: Filter & Group (Example filter: rows where a metric > 0)
        # cleaned_data = cleaned_data[cleaned_data['some_column'] > 0]

        # Step 4: Summary & Insights
        insights = analyze_data(cleaned_data)

        # Step 5: Visualizations (Optional)
        generate_plots(insights)
        
