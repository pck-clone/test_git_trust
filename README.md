# test_git_trust

Repository thử nghiệm có kiểm soát phục vụ POC phát hiện "tô xanh" (contribution graph backdating) cho đề tài **GitTrust** (HUTECH IT Got Talent 2026, đội C05).

- **Scenario A (5 commits):** Chỉ đặt lùi `GIT_AUTHOR_DATE`.
- **Scenario B (5 commits):** Đặt lùi cả `GIT_AUTHOR_DATE` và `GIT_COMMITTER_DATE` (gồm commit sửa 1 dòng và `--allow-empty`).
- **Scenario C (1 commit):** Commit đối chứng bình thường theo thời gian thực.
