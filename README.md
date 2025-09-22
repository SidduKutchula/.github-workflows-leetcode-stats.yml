# .github-workflows-leetcode-stats.yml
name: Update LeetCode Stats
on:
  schedule:
    - cron: "0 0 * * *"   # runs daily
  workflow_dispatch:

jobs:
  update-readme:
    runs-on: ubuntu-latest
    steps:
      - name: Update LeetCode Stats
        uses: austin0199/leetcode-readme-stats@latest
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          leetcode_username: Siddu_Kutchula
