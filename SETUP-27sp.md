# Spring 2027 setup checklist

This repository started as a copy of `cs5220-26sp/web`. Delete this file once
everything below is settled.

## Already updated

- Term, course URL (`/courses/cs5220/2027sp`), deploy paths, and GitHub org
  (`cs5220-27sp`) everywhere in the repository.
- Site header, home page, and syllabus now cover the CS 5220 / CS 4230 co-meet.
  The syllabus page merges the two SP27 syllabi sent to the curriculum
  committee (five assignments, in-class quizzes, 60/18/20/2 grading,
  Perlmutter and Delta).
- Lecture time `TR 10:10-11:25` and credits (CS 5220: 4, CS 4230: 3) from the SP27 class roster.
- The Schedule page is marked tentative.
- `web/_data/lectures.yml`: the 2026 topic sequence on the 2027 TR dates
  (first lecture 01-26, February break 02-16, spring break 03-30 and 04-01,
  last lecture 05-11).
- `web/_data/hw.yml`: the SP27 assignment list with dates left as TBD.
- `web/_data/news.yml`: reset; 2026 items kept as comments.
- `web/schedule.html`: week-number offset adjusted for the 2027 calendar.

## Still to decide or fill in

- [ ] Lecture room (`web/_data/logistics.yml`); the roster does not list one yet.
- [ ] TA emails, links and office hours (`web/_data/logistics.yml`); names are in, and the
      2026 staff are commented out below them.
- [ ] Instructor office hours (still the 2026 slot, Tu 4:00-5:00).
- [ ] Ed Discussion and Canvas links are removed everywhere for now. Set `discussion:` and
      `canvas:` in `web/_data/logistics.yml` to bring them back in the navbar and header.
- [ ] The OpenMP note from the CS 4XXX syllabus ("covered in lecture and examinable, no
      programming assignment") is left off the syllabus for now.
- [ ] The Programming Assignments, In-Class Quizzes and Final Project sections of the syllabus
      are commented out for now (`web/syllabus.md`).
- [ ] The Assignments page is hidden for now: removed from the navbar (`web/_data/navpages.yml`)
      and excluded from the build (`web/_config.yml`).
- [ ] Grading weights are left off the syllabus for now (emailed syllabi: 60% assignments,
      18% quizzes, 20% project, 2% evaluations, separate curves).
- [ ] Assignment and quiz dates (`web/_data/hw.yml`, and `hw:` notes in `lectures.yml`).
- [ ] Lecture order: the syllabus has MPI -> CUDA -> NVSHMEM -> Cerebras assignments and no
      OpenMP assignment; guest lectures and the Cerebras lectures are placeholders.
- [ ] Assignment write-ups in `web/hw/` are the 2026 versions (2026 dates, old numbering,
      Perlmutter only). They are not linked from the Assignments page. See the mapping in
      `web/_data/hw.yml`. Whether "Hello, Perlmutter" (2026 HW0) stays is open.
- [ ] Starter-code repos in `cs5220-27sp` are private copies of the 2026 ones, named by content:
      `hw-matmul-serial`, `hw-particles-openmp`, `hw-particles-mpi`, `hw-matmul-cerebras`,
      `hw-matmul-cerebras-dev` (staff version), `hw-spmm-cuda`. They still hold the 2026 code;
      there is no NVSHMEM starter repo yet.
- [ ] `web/Rakefile` deploys to `gg434@cslinux.cs.cornell.edu:/courses/cs5220/2027sp`; confirm
      that directory exists before `rake deploy`.
