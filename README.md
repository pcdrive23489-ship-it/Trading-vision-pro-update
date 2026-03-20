# TradeVision: Your AI-Powered Trading Journal

Welcome to TradeVision, a comprehensive, data-driven trading journal designed to help you analyze your performance, identify patterns, and achieve your financial goals. Built with Next.js, ShadCN UI, and powered by Google's Generative AI, TradeVision offers a suite of tools to elevate your trading strategy.

This document provides a complete step-by-step guide to setting up and using all the features of your TradeVision app.

## Getting Started

Follow these steps to get your application running and populated with your data.

### 1. Running the Application
First, ensure all dependencies are installed, then start the development server.
```bash
npm install
npm run dev
```
Navigate to `http://localhost:3000` in your browser to see the application.

### 2. Importing Your Data (Recommended)
The fastest way to get started is by importing your existing trade history.
- **Navigate to the "Master Data" page** using the sidebar.
- **Click "Import CSV"**. You can choose to either **append** the data to any existing trades or **replace** it entirely.
- The expected CSV format is detailed on the page. This will populate all charts, records, and analysis tools instantly.

### 3. Logging Your First Trade
If you don't have a CSV, you can start logging trades manually.
- **Click the "Log New Trade" button**, available on the header of every page.
- Fill in the details of your trade, such as the currency pair, direction, entry/exit prices, and lot size.
- You can also add notes, tag common trading mistakes, and upload a chart screenshot for later review.
- The app will automatically calculate your Profit/Loss, Pips, and Risk/Reward Ratio.

## Core Features: A Step-by-Step Guide

### 1. The Dashboard: Your Command Center
The Dashboard is the first page you see, offering a high-level overview of your entire trading operation.

-   **Quick Stats Carousel**: This rotating carousel puts your most important metrics at your fingertips. It includes your overall **Win Rate**, **Total Trades** logged, **Average Risk/Reward Ratio**, and your most **Profitable Trading Pair**.
-   **Profit/Loss Chart**: A dynamic area chart that visualizes your cumulative profit and loss. You can toggle the timeframe between **Day, Week, Month, Year, and All-Time** to see your equity curve's growth.
-   **Session Performance**: This bar chart breaks down your net profitability by trading session (**Asian, London, New York**), helping you immediately identify which session you perform best in.
-   **Recent Trades**: A quick-view table of your last five trades for easy reference.

### 2. The Trade Journal: Log & Review with Precision
The journal is the heart of the application, with two distinct views for your convenience.

-   **List View (`/journal-list`)**: This is a detailed, accordion-style list of every trade.
    -   **Search & Sort**: Use the search bar to filter by symbol (e.g., "EURUSD") or sort by date.
    -   **Detailed Information**: Click on any trade to expand it and see all its details, including entry/exit prices, SL/TP, notes, mistakes, and your chart screenshot.
    -   **Edit & Delete**: Each trade can be edited or deleted directly from this view.
-   **Calendar View (`/journal`)**: This view provides a powerful monthly grid of your performance, similar to professional trading journals.
    -   **Daily Performance**: Each day cell shows the **day's P/L** and the **number of trades**. The cell is colored green for profit, red for loss, and gray for no activity.
    -   **Daily Trade List**: Click on any day in the calendar to see a list of all trades made on that specific day.
    -   **Weekly & Account Summaries**: The sidebar provides a weekly P/L summary for the selected month and a snapshot of your all-time account statistics (Win %, Profit Factor, Expectancy).

### 3. Performance Analysis: Uncover Your Edge
This section provides powerful analytical tools to find patterns in your trading.

-   **AI-Suggested Insights**: Click the **"Generate Insights"** button on the "AI Insights" tab. The application sends your anonymized trade data to a Generative AI model, which returns personalized, actionable recommendations to improve your strategy.
-   **Mistake Analysis**: This pie chart visualizes the frequency of your logged trading mistakes (e.g., FOMO, Revenge Trading), helping you pinpoint and correct bad habits.
-   **Risk Management Insights**: Track your **Average Risk/Reward Ratio** and **Profit Ratio** (Gross Profit / Gross Loss) against set targets with clear progress bars.
-   **Instrument Profitability**: A bar chart shows which currency pairs are your biggest winners and losers, helping you decide where to focus your attention.

### 4. Session & Time-Based Analysis: Find Your Golden Hours
This page helps you understand *when* you perform at your best.

-   **Overall Session Performance**: The main chart shows your total P/L for the Asian, London, and New York sessions.
-   **Daily Trade Filtering**: The "Trades by Session" card allows you to pick a specific date and view a filtered list of trades for each of the three major sessions, helping you analyze a single day's activity.

### 5. Trading Records: Celebrate Your Milestones
This page automatically tracks and displays your all-time best and worst performances.

-   **Single Trades**: See your single **Highest Win** and **Highest Loss**.
-   **Daily Records**: Your **Best P/L Day** and **Worst P/L Day**.
-   **Weekly Records**: Your **Best Week** and **Worst Week**.

### 6. Financial Income Planner: Chart Your Financial Future
The planner is a powerful projection tool to set and track financial goals.

-   **Setup (`/planner-master-data`)**: You must first visit the "Planner Data" page. Here you can set:
    -   **Opening Balances** for your accounts (Forex, Online, Indian Market).
    -   **Yearly Income & Savings Targets**.
    -   **Monthly Withdrawal Targets** for each account.
    -   **Target Daily Profit %** for each account, each month.
    -   **AI Assistant**: Use the AI assistant to get realistic suggestions for withdrawal amounts and profit targets based on your account balances.
-   **Main Planner View (`/planner`)**: Once set up, this page displays your projections.
    -   **Yearly Summary**: View your projected opening/closing balances, net P/L, and progress towards your income and savings targets.
    -   **Visualizations**: Toggle between two charts:
        -   **Balance Growth Chart**: An area chart showing the projected compounded growth of your accounts over the year.
        -   **P/L vs. Withdrawals Chart**: A bar chart comparing your projected monthly net profit against your planned withdrawals.
    -   **Monthly Log**: Drill down into any month to see a day-by-day simulated log of your account's growth based on your targets.

### 7. Master Data Management: Full Control Over Your Data
This page gives you full control over your trading history.

-   **CSV Import/Export**: Export your entire trade history to a CSV file for backup or external analysis. Import trades from a CSV to bulk-add your history.
-   **Delete All Data**: A secure, one-click option to wipe all trading data from the application's local storage.

## Technical Stack
- **Framework**: Next.js (App Router)
- **UI**: React, TypeScript, ShadCN UI, Tailwind CSS
- **AI Functionality**: Google AI & Genkit
- **Charts**: Recharts
- **State Management**: React Context
- **Local Storage**: All data is stored securely in your browser's local storage.
- **Theming**: Light and Dark modes with `next-themes`.
