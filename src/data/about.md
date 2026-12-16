Hey there! I'm Alexander, a principal engineer working on edge AI, video streaming, and distributed systems, with about 20 years behind me, most recently at Motional and Cartrack.

I enjoy working on challenging architectures, mentoring talented teams, and bringing people together across teams to build great things—smoothly and efficiently. While C++, Go, and Python are my primary working languages, I was lucky enough to get some production experience with Elixir—and honestly, it was a blast! There's something about its elegant approach to functional programming and distributed systems that really resonates with me.

Right now most of my evenings go into putting LLMs and vision models on cheap boards with an NPU, and seeing how far that goes before the thermals or the vendor SDK give up. The long-term toy is a drone flown by an on-board LLM from live telemetry, with no cloud in the loop.

Outside of work, I'm a dedicated Vim enthusiast. My [Vim configuration](https://github.com/astavonin/configs/blob/master/nvim/init.vim) has been a labor of love for over a decade, constantly evolving to make my workflow as efficient and seamless as possible.

I'm also passionate about sharing knowledge—whether it's through tech talks, open-source contributions, or just helping others level up. You can check out my [LinkedIn](https://www.linkedin.com/in/astavonin/), browse my [GitHub](https://github.com/astavonin), or take a look at my [CV](https://docs.google.com/document/d/1B6FkmPzpCt1JsvCKw_fOGAZDPGMYh91Rvph19mPAgjQ/edit?usp=sharing) to see what I've been up to.

When I'm not at my keyboard, I love traveling, capturing beautiful [nature shots](https://www.instagram.com/kaapython/) and [portraits](https://www.instagram.com/alexandveronika/), and spending time with my German Shepherd, [Molly](/img/molly.jpeg)—she brings so much joy to my life!

## Book

[Высокопроизводительный Go. Руководство по оптимизации](https://bhv.ru/product/vysokoproizvoditelnyj-go-rukovodstvo-po-optimizatsii/) — БХВ, 2026, 256 pages, ISBN 978-601-12-9654-0. It's the Russian translation of my [Go Optimization Guide](https://github.com/astavonin/go-optimization-guide) (1.2k stars on GitHub), which stays free and open in English at [goperf.dev](https://goperf.dev): memory and the heap/stack split, goroutine scheduling, data structure choice, atomics and profiling, built around one gRPC/TLS/HTTP-2 service taken through rising load.

## Glass-to-Glass

[Glass-to-Glass Video Pipelines](https://gtog.dev) — a camera lens at one end, a display at the other, and what every stage in between actually costs on cheap ARM hardware. Measured capture, encode, vendor ISP/VPU/NPU behaviour and hardware CI on a Raspberry Pi 5 and an Orange Pi 6 Plus, with the date, kernel and command recorded behind every number, and corrections left visible where an earlier page turned out to be wrong. Next up is edge AI on the NPU: vision models and small LLMs running on the board itself. The guide's source is on [GitHub](https://github.com/astavonin/glass-to-glass); the C++23 and Bazel implementation it discusses lives in [pi-cam-capture](https://github.com/astavonin/pi-cam-capture).

## Talks and Articles

- [Architecture: What It Is and How to Approach It.](https://docs.google.com/presentation/d/18Uj8dVxu3e-0ELZy6LqvNENcLzdy_MhLfHJiAdLxW0g/edit) DevFest 2025.
- [How to Structure a Project for a Smooth Experience.](https://docs.google.com/presentation/d/1eusLUNpu1eOugbAPnrL0eoVA1P-U6U0SINnCTSBOkQg/edit) DevFest 2024.
- [Distributed Systems: formal modeling and verification.](https://www.meetup.com/golangsg/events/292660154/) GoSG, 2023.
- [Why do you need a monorepo?](https://www.meetup.com/golangsg/events/287205376/) GoSG, 2022.
- [What should we expect from Generics?](https://www.meetup.com/golangsg/events/278234566/) GoSG, 2021.
- [Tests automation: theory and practice.](https://www.meetup.com/golangsg/events/275822892/) GoSG, 2021.
- [All you need to know about error handling.](https://www.meetup.com/golangsg/events/266039423/) GoSG, 2019.
- [Practical Go reflection.](https://www.meetup.com/golangsg/events/262993440/) GoSG, 2019.
- [Active objects: How to remove mutexes from your codebase.](https://www.meetup.com/golangsg/events/259786198/) GoSG, 2019.
- [CMake best practices and project structuring.](https://www.meetup.com/cpp-singapore/events/233030251/) C++ Singapore, 2016.
- Rust's killer features, RSDN Magazine #1-2, 2013.
- TrustedBSD in Mac OS X, RSDN Magazine #4, 2012.
