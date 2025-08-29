# risk-visualisation-tool
The Python script uses the matplotlib library to create data visualizations from simulated audit findings. It defines separate functions, create_pie_chart and create_bar_chart, to generate and display different chart types.
import matplotlib.pyplot as plt

def create_pie_chart(risks: list, counts: list):
    """
    Creates and displays a basic pie chart of risk exposure.
    """
    plt.pie(counts, labels=risks, autopct='%1.1f%%')
    plt.title("Risk Exposure by Category")
    plt.show()

def create_bar_chart(risks: list, counts: list):
    """
    Creates and displays a basic bar chart of risk exposure.
    """
    plt.bar(risks, counts)
    plt.title("Risk Exposure by Category")
    plt.xlabel("Risk Category")
    plt.ylabel("Number of Findings")
    plt.show()

def main():
    """
    Main function to run the risk visualization tool.
    """
    # Simulated audit findings data
    risk_categories = ['Compliance Issues', 'IT Risks', 'Financial Errors', 'Operational Risks']
    finding_counts = [15, 25, 10, 5]

    # Create the charts
    create_pie_chart(risk_categories, finding_counts)
    create_bar_chart(risk_categories, finding_counts)

if __name__ == "__main__":
    main()
