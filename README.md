# Goodreads Books with Many Ratings

An interactive R Shiny app for exploring a dataset of books with at least 200,000 Goodreads ratings.

**Live app:** [Goodreads Books with Many Ratings](https://eea1.shinyapps.io/Goodreads_books_with_many_ratings/)

The app includes 1,700 book records with title, author, average rating, number of ratings, page count, and the Erdem's personal rating.

## Features

- Filter books by page count, average rating, number of ratings, and personal rating.
- Browse matching books in an interactive table.
- Use the "I'm Feeling Lucky" tab to discover a random matching book with its cover and details.
- Open each recommended book directly on Goodreads.

## Related visualization

This ggplot2 chart is a separate analysis and is not part of the Shiny app. It visualizes the 250 most-rated books.

![Number of ratings versus average rating](goodreads_plot_with_images.png)

## Data collection

`goodreads_books_with_many_ratings.py` uses Selenium to collect Goodreads list and book details and download cover images. It is intended for updating the local dataset.

The script prompts for Goodreads credentials and requires a ChromeDriver compatible with the installed Chrome browser.

## Project files

- `goodreads_books_with_many_ratings.csv` - book data used by the app.
- `ui.R` - Shiny user interface.
- `server.R` - Shiny server and filtering logic.
- `goodreads_books_with_many_ratings.py` - Selenium data collection script.
- `goodreads_books_with_many_ratings_ggplot.R` - ggplot2 visualization script.
- `goodreads_plot_with_images.png` - generated ratings visualization.
- `www/` - downloaded book cover images.
