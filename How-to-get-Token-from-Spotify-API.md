1. Access following link:

https://accounts.spotify.com/authorize?client_id=f78abfa8d75a427b93759849c41c0f46&scopes=playlist-read-private&response_type=code&redirect_uri=https%3A%2F%2Fapi-university.com%2F

2. Get code from URL:
AQAiFvJC32O68uEfrMZVGUJyHTlOdbr08-26YTPG16G9NgK2_ZgXgDltVC7a59gfImdQcgqqdpyJBxh23DfG3YVmzsVPHM3gf7_pdfIBS5bWwDwwCnvkXmNeCjXGjLh50spz7y72CdQr0-KGZdAiESuYaMFMqZAM8kvTQaD4_8Z2nlL-GZegYAtIw0hOP56hWQ

3. Substitute where code begins and start it in terminal:
curl -H "Authorization: Basic Zjc4YWJmYThkNzVhNDI3YjkzNzU5ODQ5YzQxYzBmNDY6YjRjMjFkYjcxM2VmNGE2NmFiOGJhMjE1NmU2YWI0NmI=" -d grant_type=authorization_code -d code=AQAiFvJC32O68uEfrMZVGUJyHTlOdbr08-26YTPG16G9NgK2_ZgXgDltVC7a59gfImdQcgqqdpyJBxh23DfG3YVmzsVPHM3gf7_pdfIBS5bWwDwwCnvkXmNeCjXGjLh50spz7y72CdQr0-KGZdAiESuYaMFMqZAM8kvTQaD4_8Z2nlL-GZegYAtIw0hOP56hWQ -d redirect_uri=https%3A%2F%2Fapi-university.com%2F https://accounts.spotify.com/api/token

4. Get access token and substitute in:
curl -H "Authorization: Bearer BQC79LelC9zqUlXYvUUFLTHKmIZa5GLEDvwoQA5cx1WqBtDln43b3iOJ8n7L-sjfCAKBMxAJc12qcbQDVdmlxlPr_roQWHKN_fusTI6roW2gLi6H3FQhy6Yeov-HfNNEBr5ytv8hDmSMmyvUqgw" https://api.spotify.com/v1/me