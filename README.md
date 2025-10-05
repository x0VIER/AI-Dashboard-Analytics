_# AI-Dashboard-Analytics

Interactive AI analytics dashboard built with Streamlit and Plotly for real-time LLM usage metrics.

![AI-Dashboard-Analytics Cover](images/cover.png)

## 🚀 Features

- **Real-Time Metrics**: Monitor LLM usage and performance in real-time.
- **Interactive Visualizations**: Use Plotly to create interactive charts and graphs.
- **Customizable Dashboards**: Easily customize the dashboard to display the metrics you care about most.
- **Data Caching**: Redis is used to cache data for fast dashboard loading.

## 🛠️ Tech Stack

- **Python**: Core programming language.
- **Streamlit**: For the interactive web interface.
- **Plotly**: For creating interactive visualizations.
- **Pandas**: For data manipulation and analysis.
- **Redis**: For data caching.

## 📦 Installation

```bash
pip install -r requirements.txt
streamlit run src/app.py
```

## Usage

1.  **Connect to Data Source**: Configure the app to connect to your LLM usage data source.
2.  **Run the App**: Use the Streamlit CLI to launch the dashboard.
3.  **Analyze Metrics**: Interact with the dashboard to analyze your LLM usage and performance.
_
