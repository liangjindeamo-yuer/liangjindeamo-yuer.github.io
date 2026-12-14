---
layout: default
permalink: /
title: "About Me"
redirect_from:
  - /about/
  - /about.html
---

<main class="home">
  <section class="intro" aria-labelledby="profile-name">
    <div class="portrait">
      <svg viewBox="0 0 560 360" fill="none" stroke="currentColor" stroke-width="0.85" aria-hidden="true">
        {% for i in (0..30) %}
          <path d="M0 {{ i | times: 2 | plus: 125 }} C160 {{ i | times: 6 | plus: 300 }}, 154 {{ i | times: 8 | minus: 170 }}, 295 180 S460 {{ i | times: 10 | minus: 80 }}, 560 {{ i | times: 4 | plus: 118 }}"/>
        {% endfor %}
      </svg>
      <img src="{{ site.author.avatar | prepend: '/images/' | relative_url }}" alt="{{ site.author.name }}" fetchpriority="high">
    </div>
    <h1 id="profile-name">{{ site.author.name }} <span lang="zh-CN">鲁昱</span></h1>
    <div class="bio">
      <p>I’m a Ph.D. student in the <a href="http://minds.geestack.com/">Mobile Intelligent Networks and Systems (Minds) Lab</a> at <a href="https://www.sjtu.edu.cn/">Shanghai Jiao Tong University</a>. My research focuses on mobile computing, the Internet of Things, and artificial intelligence.</p>
      <p lang="zh-CN">我是上海交通大学计算机学院 Minds 实验室 2022 级直博生，主要研究移动计算及其在物联网和人工智能中的应用。</p>
      <div class="contacts">
        <a href="mailto:{{ site.author.email }}"><i class="fa-solid fa-envelope" aria-hidden="true"></i>Email</a>
        <a href="{{ site.author.googlescholar }}"><i class="ai ai-google-scholar" aria-hidden="true"></i>Google Scholar</a>
        <a href="https://github.com/{{ site.author.github }}"><i class="fa-brands fa-github" aria-hidden="true"></i>GitHub</a>
        <a href="{{ site.author.orcid }}"><i class="ai ai-orcid" aria-hidden="true"></i>ORCID</a>
      </div>
    </div>
  </section>
  <div class="background">
    <section class="news">
      <h2>News</h2>
      <ul>
        <li>
          <time datetime="2026-11">Nov 2026</time>
          <span>AAAI 2027 accepted both our papers, <a href="/publications/#RASLi">RASLi</a> and <a href="/publications/#SpikingJEPA">SpikingJEPA</a>. I am the corresponding author on both.</span>
        </li>
        <li>
          <time datetime="2026">2026</time>
          <span><a href="/publications/#CAIM">CAIM</a> was accepted by IEEE Transactions on Networking.</span>
        </li>
        <li>
          <time datetime="2026-10">Oct 2026</time>
          <span>Our papers <a href="/publications/#Ventrilo">Ventrilo</a> and <a href="/publications/#XBandGS">XBandGS</a> appeared at ACM MobiCom 2026.</span>
        </li>
        <li>
          <time datetime="2026-07">Jul 2026</time>
          <span>We presented <a href="/publications/#SC2A-DKF">SC²A-DKF</a> for image denoising at WAICA 2026.</span>
        </li>
        <li>
          <time datetime="2026-06">Jun 2026</time>
          <span>Our paper on <a href="/publications/#Lantern">Lantern</a> for multimodal emotion recognition was accepted by Peer-to-Peer Networking and Applications (PPNA).</span>
        </li>
        <li>
          <time datetime="2026-05">May 2026</time>
          <span><a href="/publications/#icml26">Listening Through the Noise</a> was selected for a <strong>Spotlight</strong> at ICML 2026.</span>
        </li>
        <li>
          <time datetime="2025-11">Nov 2025</time>
          <span><a href="/publications/#Aucom">Aucom</a> was accepted by IEEE Transactions on Mobile Computing.</span>
        </li>
        <li>
          <time datetime="2025-10">Oct 2025</time>
          <span>IEEE BIBM 2025 accepted our papers on <a href="/publications/#ECG">pacemaker recognition</a> and <a href="/publications/#MRI">MRI super-resolution</a>.</span>
        </li>
        <li>
          <time datetime="2025-09">Sep 2025</time>
          <span><a href="/publications/#MODepth">MODepth</a> was accepted at SIGGRAPH Asia 2025.</span>
        </li>
        <li>
          <time datetime="2025-05">May 2025</time>
          <span><a href="/publications/#AMSER+">Amser+</a> was accepted by the IEEE Internet of Things Journal.</span>
        </li>
      </ul>
      <a class="all-papers" href="{{ '/publications/' | relative_url }}">All publications <span aria-hidden="true">→</span></a>
    </section>
    <section class="history education">
      <h2>Education</h2>
      <ul>
        <li>
          <strong>Shanghai Jiao Tong University</strong>
          <small>Sep 2022 – Present</small>
          Ph.D. in Computer Science and Technology<br>
          Advisor: Prof. Guangtao Xue
          <span lang="zh-CN">上海交通大学 · 计算机科学与技术博士在读<br>导师：薛广涛教授</span>
        </li>
        <li>
          <strong>Shanghai Jiao Tong University</strong>
          <small>Sep 2018 – Jun 2022</small>
          B.Eng. in Information Security
          <span lang="zh-CN">上海交通大学 · 信息安全专业工学学士</span>
        </li>
        <li>
          <strong>Jianyang Middle School, Sichuan</strong>
          <small>Sep 2015 – Jun 2018 · Senior high</small>
          <small>Sep 2012 – Jun 2015 · Junior high</small>
          <span lang="zh-CN">四川省简阳中学 · 初中部及高中部</span>
        </li>
      </ul>
    </section>
    <section class="history experience">
      <h2>Experience</h2>
      <ul>
        <li>
          <img src="{{ '/images/kosmo.png' | relative_url }}" alt="" width="40" height="40">
          <div>
            <strong>Hesai Technology</strong><br>
            Algorithm Intern, Kosmo
            <span lang="zh-CN">上海禾赛科技有限公司 · Kosmo 算法实习生</span>
          </div>
        </li>
        <li>
          <img src="{{ '/images/microsoft.svg' | relative_url }}" alt="" width="40" height="40">
          <div>
            <strong>Microsoft Research Asia</strong><br>
            Research Intern, Shanghai Wireless Group<br>
            Shanghai, China · Supervisor: <a href="https://www.cs.utexas.edu/~lili/">Prof. Qiu</a>
            <span lang="zh-CN">微软亚洲研究院 · 研究实习生</span>
          </div>
        </li>
      </ul>
    </section>
  </div>
</main>
