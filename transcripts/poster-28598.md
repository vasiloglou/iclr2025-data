# Poster 28598

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/28598

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hello, we are the authors of MME RealWorld. In this paper, we introduce MME RealWorld, a comprehensive benchmark designed to evaluate the safety and reliability of multimodal large language models in high resolution and real-world scenarios.
Cover the benchmarks for multi-modal large language models have three key issues. The first, small data size. Most content fewer than 10,000 samples limiting comprehensive evaluation and comparison. The second, low annotation quality. Many rely on annotated tools like GPT which can compromise accuracy and consistency. The third, simplistic tasks.
Models like GPT-4 also often achieve higher accuracy masking true performance gaps. To address these issues, we developed MME Reward, the largest and most challenging fully manually annotated evaluation benchmark to date. MME Reward stands out in four key ways.
The first scale is the largest manually annotated benchmark with over 29,000 image simple pairs ensuring reliable evaluation. The second diversity covering five image domains and over 50 sub -tasks. The third resolution images averaging 2 ,000 and over 1,000.
Pixels. Testing model's ability to handle fine degrees. The first difficulty, even tough models score below 60 % indicating significant room for improvement in high resolution tasks.
Next, let's look at the data sources and annotation process. It covers 6 disk task scenarios and 50 image categories like remote sensing and financial charts. The data sets include 300 ,000 images from over 20 public data set and open web sources.
Flexing reward complexity. Finally, annotation quality is ensured by over 20 annotators and 7 multimodal experts with multiple reviews for accuracy.
We created MMB Reward Chinese, a Chinese evaluation set within MMB Reward with strict quality control for accuracy, unlike translated benchmarks, it uses real Chinese data such as financial reports and street signs annotated by native speakers to avoid translation errors.
Here are some examples from our benchmark with multiple choice questions for easier evaluation. Tasks include recognizing a phone number, identifying vehicles in a parking lot, and predicting a car's directions in autonomous driving, reflecting real-world scenarios. This figure shows the scores of top multimodal large language models on our benchmark.
Revealing struggles within image detail perception. There are clear gaps in areas like remote sensing, autonomous driving, where advanced perception and reasoning are needed. These gaps highlight the need for continued research to improve multi-modal models for real -world applications.
On this page, we compare three core metrics used in the benchmark. The key findings include weaker models rarely choose E and often provide incorrect answers. Stronger open source models match closed source models in simple tasks. In complex tasks, closed source models excel in E accuracy, while open source models show consistent E rates across tasks.
In summary, open source models perform similarly to closed source models in simple tasks, but fall short in complex ones, where closed source models better align with human values. This highlights the need for improvement in open source models.
In conclusion, we have made all the data fully open source and available for the community. We encourage everyone to download and use the data for future research and development.
