<template>
  <div class="site-page">
    <div class="site-content">
      <header class="profile-header">
        <img class="avatar" alt="avatar" src="../assets/avatar.png">
        <div class="identity">
          <h1 class="name">{{ c.name }}</h1>
          <div class="positions">
            <div v-for="position in c.positions" :key="position.role" class="position">
              <p class="role">{{ position.role }}</p>
              <p class="affiliation">{{ position.affiliation }}</p>
            </div>
          </div>

          <nav class="social-row">
            <a class="social-link social-link--email" href="mailto:yangliu.nlp@gmail.com" title="yangliu.nlp [at] gmail.com" aria-label="Email">
              <v-icon name="fa-envelope-square" scale="1.5"/>
            </a>
            <a class="social-link social-link--scholar" href="#" title="Google Scholar" aria-label="Google Scholar" @click.prevent="googlscholar">
              <v-icon name="ai-google-scholar-square" scale="1.5"/>
            </a>
            <a class="social-link social-link--cv" href="#" title="CV" aria-label="CV" @click.prevent="pdf">
              <v-icon name="ai-cv-square" scale="1.5"/>
            </a>
            <a class="social-link social-link--github" href="#" title="GitHub" aria-label="GitHub" @click.prevent="github">
              <v-icon name="fa-github-square" scale="1.5"/>
            </a>
            <a class="social-link social-link--x" href="#" title="X" aria-label="X" @click.prevent="twitter">
              <v-icon name="fa-square-x-twitter" scale="1.5"/>
            </a>
            <a class="social-link social-link--linkedin" href="#" title="LinkedIn" aria-label="LinkedIn" @click.prevent="linkedin">
              <v-icon name="bi-linkedin" scale="1.5"/>
            </a>
          </nav>
        </div>
      </header>

      <main class="main">
        <p class="bio">{{ c.bio }}</p>

        <div class="collab-note">
          <p class="collab-text">
            {{ c.collab.prefix }}<a class="collab-link" href="mailto:yangliu.nlp@gmail.com">{{ c.collab.linkText }}</a>{{ c.collab.suffix }}
          </p>
          <p class="collab-policy">{{ c.collab.policy }}</p>
        </div>

        <!-- News 暂时隐藏；恢复时去掉这层注释即可，内容在语言文件的 news 里
        <section class="section">
          <h2 class="section-title">{{ c.sections.news }}</h2>
          <ul class="plain-list news-list">
            <li v-for="news in c.news" :key="news.date + news.title" class="news-item">
              <span class="news-date">{{ news.date }}</span>
              <span class="news-body">
                <a v-if="news.url" :href="news.url" target="_blank" class="news-link">{{ news.title }}</a>
                <span v-else>{{ news.title }}</span>
                <span v-if="news.note" class="news-note"> {{ news.note }}</span>
              </span>
            </li>
          </ul>
        </section>
        -->

        <!-- Research Interests 暂时隐藏；恢复时去掉这层注释即可，研究地图在 ResearchMap.vue 里
        <section class="section">
          <h2 class="section-title">{{ c.sections.interests }}</h2>
          <research-map :papers="paperById"/>
        </section>
        -->

        <section class="section">
          <h2 class="section-title">{{ c.sections.awards }}</h2>
          <ul class="plain-list award-list">
            <li v-for="award in c.awards" :key="award.url">
              <a class="text-link" :href="award.url" target="_blank">{{ award.label }}</a>{{ award.suffix }}
            </li>
          </ul>
        </section>

        <section ref="pubSection" class="section">
          <h2 class="section-title">{{ c.sections.publications }}</h2>
          <template v-for="category in visiblePublicationCategories" :key="category.label">
            <h3 class="section-subtitle">{{ category.label }}</h3>
            <div v-for="publication in category.groups" :key="category.label + '-' + (publication.year || 'flat')" class="pub-group">
              <div v-if="publication.year" class="pub-year">{{ publication.year }}</div>
              <ol class="pub-list">
              <li v-for="paper in publication.papers" :key="paper.id" class="pub-item">
                <div class="pub-thumb" :style="getPaperThumbStyle(paper)"></div>
                <div class="pub-text">
                  <a v-if="paper.titleURL" class="pub-title" :href="paper.titleURL" target="_blank">{{ paper.title }}</a>
                  <span v-else class="pub-title pub-title--plain">{{ paper.title }}</span>
                  <div class="pub-authors">
                    <template v-for="(auther, index) in paper.authers" :key="auther + index">
                      <span :class="{ 'is-me': auther === paper.boldAuther }">{{ auther }}</span>
                      <template v-if="index !== paper.authers.length - 1">
                        <span v-if="index === paper.authers.length - 2 && paper.authers.length > 2">, and </span>
                        <span v-else-if="index === paper.authers.length - 2"> and </span>
                        <span v-else>, </span>
                      </template>
                    </template>
                    <span v-if="paper.authers.length === 1" class="author-note">{{ c.pubUI.singleAuthored }}</span>
                  </div>
                  <div class="pub-venue">
                    <em>{{ paper.conference }}.</em>
                    <span v-if="paper.tag" class="pub-tag" :class="{ 'pub-tag--best': isBestPaper(paper.tag) }">{{ paper.tag }}</span>
                  </div>
                  <div v-if="(paper.resources && paper.resources.length) || paper.bibtex" class="pub-resources">
                    <a v-for="(resource, index) in paper.resources" :key="resource.name + index"
                       class="pub-resource" :href="resource.url" target="_blank">{{ formatResourceName(resource.name) }}</a>
                    <a v-if="paper.bibtex" class="pub-resource" :class="{ 'is-open': openBibs[paper.id] }" href="#" @click.prevent="toggleBib(paper.id)">
                      {{ openBibs[paper.id] ? c.pubUI.hideBibtex : c.pubUI.bibtex }}
                    </a>
                  </div>
                  <div v-if="paper.bibtex && openBibs[paper.id]" class="pub-bibtex">
                    <button class="pub-bibtex-copy" type="button" @click="copyBib(paper.bibtex, paper.id)">
                      {{ copiedBib === paper.id ? c.pubUI.copied : c.pubUI.copy }}
                    </button>
                    <pre class="pub-bibtex-text">{{ paper.bibtex }}</pre>
                  </div>
                </div>
              </li>
            </ol>
            </div>
          </template>
          <button v-if="totalPapers > PUB_PREVIEW_COUNT" class="pub-toggle" type="button" :aria-expanded="pubsExpanded" @click="togglePubs">
            {{ pubsExpanded ? c.pubUI.showLess : c.pubUI.showAll }}
            <span class="pub-toggle-icon" :class="{ 'is-open': pubsExpanded }" aria-hidden="true">▾</span>
          </button>
        </section>

        <!-- 博客：主页只列目录，点标题进入全文；文章在 src/posts/ 下用 Markdown 编写 -->
        <section v-if="posts.length" id="blog" class="section">
          <h2 class="section-title">{{ c.sections.blog }}</h2>
          <ul class="plain-list blog-list">
            <li v-for="post in posts" :key="post.slug" class="blog-item">
              <span class="blog-date">{{ post.date }}</span>
              <span class="blog-body">
                <router-link class="blog-link" :to="{ name: 'post', params: { slug: post.slug } }">{{ post.title }}</router-link>
                <span v-if="post.draft" class="blog-draft">{{ c.blogUI.draft }}</span>
              </span>
            </li>
          </ul>
        </section>

        <section class="section">
          <h2 class="section-title">{{ c.sections.experience }}</h2>
          <ol class="plain-list exp-list">
            <li v-for="exp in c.experience" :key="exp.date" class="exp-item">
              <span class="exp-date">{{ exp.date }}</span>
              <span class="exp-role">{{ exp.role }}</span>
              <span class="exp-desc">{{ exp.desc }}</span>
            </li>
          </ol>
        </section>

        <section class="section">
          <h2 class="section-title">{{ c.sections.skills }}</h2>
          <div v-for="skill in c.skills" :key="skill.label" class="skill-row">
            <span class="skill-label">{{ skill.label }}</span>
            <ul class="plain-list chip-list">
              <li v-for="item in skill.items" :key="item" class="chip">{{ item }}</li>
            </ul>
          </div>
        </section>

        <!-- 链接和审稿都比较短，宽屏时并排两栏 -->
        <div class="section-pair">
          <section class="section">
            <h2 class="section-title">{{ c.sections.links }}</h2>
            <ul class="plain-list link-list">
              <li v-for="link in c.links" :key="link.url">
                <span class="link-label">{{ link.label }}</span><a class="text-link" :href="link.url" target="_blank">{{ link.text }}</a>
              </li>
            </ul>
          </section>

          <section class="section">
            <h2 class="section-title">{{ c.sections.reviewing }}</h2>
            <h3 class="section-subtitle">{{ c.reviewCategories.conference }}</h3>
            <ul class="plain-list chip-list">
              <li v-for="venue in REVIEW_CONFERENCES" :key="venue" class="chip">{{ venue }}</li>
            </ul>
            <h3 class="section-subtitle">{{ c.reviewCategories.workshop }}</h3>
            <ul class="plain-list reviewer-list">
              <li v-for="workshop in REVIEW_WORKSHOPS" :key="workshop">{{ workshop }}</li>
            </ul>
          </section>
        </div>

        <section class="section">
          <h2 class="section-title">{{ c.sections.resources }}</h2>
          <ul class="plain-list resource-list">
            <li><a class="text-link" target="_blank" href="https://aclanthology.org">ACL Anthology</a></li>
            <li><a class="text-link" target="_blank" href="https://huggingface.co/spaces/teelinsan/aclpubcheck">ACL Pub Check</a></li>
            <li><a class="text-link" target="_blank" href="https://aideadlin.es">AI Conference Deadlines</a></li>
            <li><a class="text-link" target="_blank" href="https://ccfddl.com">CCF Deadlines</a></li>
            <li><a class="text-link" target="_blank" href="https://mycolor.space">ColorSpace</a></li>
            <li><a class="text-link" target="_blank" href="https://g.co/kgs/J1DzL4w">HEX to CMYK</a></li>
            <li><a class="text-link" target="_blank" href="https://csrankings.org">CS Rankings</a></li>
            <li><a class="text-link" target="_blank" href="https://capitalizemytitle.com/">Case Converter</a></li>
            <li><a class="text-link" target="_blank" href="https://openreview.net/group?id=aclweb.org/ACL/ARR">ACL Rolling Review</a></li>
          </ul>
        </section>

        <visitor-map/>

        <footer class="footer">
          © 2026 · {{ c.footer.developedByPrefix }}
          <a class="text-link" href="https://nlply.tech/">{{ c.name }}</a>
          {{ c.footer.and }}
          <a class="text-link" href="https://claude.com/claude-code" target="_blank">Claude Code</a>
          <template v-if="c.footer.developedBySuffix">{{ c.footer.developedBySuffix }}</template>
          · {{ c.footer.lastUpdated }}
        </footer>
      </main>
    </div>
    <n-back-top :right="40" :bottom="40"/>
  </div>
</template>

<script>

import {defineComponent, ref, computed, nextTick} from 'vue'
import {useContent} from '@/locales'
import {posts} from '@/blog'
import VisitorMap from '@/components/VisitorMap.vue'
import ResearchMap from '@/components/ResearchMap.vue'

export default defineComponent({
  components: {VisitorMap, ResearchMap},
  setup() {
    // 当前语言的文案包；论文数据本身不翻译，保留原文
    const c = useContent()

    const publications = ref([
        {
          'year': 2026,
          'papers': [
            {
          id: 'preprint-2026-post-training-value-preferences',
          title: 'How Does Post-Training Shape LLM Value Preferences?',
          titleExplain: '',
          titleURL: 'https://arxiv.org/abs/2610.33371',
          authers: ['Yang Liu', 'Shaoyang Xu', 'Masahiro Kaneko', 'Chengzhi Zhong', 'Wenxuan Zhang', 'Chenhui Chu'],
          boldAuther: 'Yang Liu',
          conference: 'arXiv 2026',
          arxiv: true,
          resources: [
            {
              name: '[code]',
              url: 'https://github.com/ku-nlp/llm-value-preferences'
            },
          ],
          bibtex: `@misc{liu2026doesposttrainingshapellm,
      title={How Does Post-Training Shape LLM Value Preferences?},
      author={Yang Liu and Shaoyang Xu and Masahiro Kaneko and Chengzhi Zhong and Wenxuan Zhang and Chenhui Chu},
      year={2026},
      eprint={2610.33371},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2610.33371},
}`
        },
            {
          id: 'preprint-2026-speak-vs-know',
          title: 'Speak vs. Know: Balancing Behavior and Knowledge Distributions of Large Language Models',
          titleExplain: '',
          titleURL: 'https://arxiv.org/abs/2610.27648',
          authers: ['Yang Liu', 'Masahiro Kaneko', 'Chenhui Chu'],
          boldAuther: 'Yang Liu',
          conference: 'arXiv 2026',
          arxiv: true,
          resources: [
            {
              name: '[code]',
              url: 'https://github.com/ku-nlp/speak-vs-know'
            },
          ],
          bibtex: `@misc{liu2026speakvsknowbalancing,
      title={Speak vs. Know: Balancing Behavior and Knowledge Distributions of Large Language Models},
      author={Yang Liu and Masahiro Kaneko and Chenhui Chu},
      year={2026},
      eprint={2610.27648},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2610.27648},
}`
        },
            {
          id: 'preprint-2026-sentence-contextual-entrainment',
          title: 'Sentence-Level Contextual Entrainment in Large Language Models',
          titleExplain: '',
          titleURL: 'https://arxiv.org/abs/2606.24077',
          authers: ['Yang Liu', 'Chenhui Chu'],
          boldAuther: 'Yang Liu',
          conference: 'arXiv 2026',
          arxiv: true,
          resources: [
            {
              name: '[code]',
              url: 'https://github.com/ku-nlp/Sentence-Level_Contextual_Entrainment_in_LLMs'
            },
          ],
          bibtex: `@misc{liu2026sentencelevelcontextualentrainmentlarge,
      title={Sentence-Level Contextual Entrainment in Large Language Models},
      author={Yang Liu and Chenhui Chu},
      year={2026},
      eprint={2606.24077},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2606.24077},
}`
        },
            {
          id: 'understanding-prompt-sensitivity-2026',
          title: 'Understanding the Prompt Sensitivity',
          titleExplain: '',
          titleURL: 'https://arxiv.org/abs/2604.18389',
          authers: ['Yang Liu', 'Chenhui Chu'],
          boldAuther: 'Yang Liu',
          conference: 'ACL 2026',
          resources: [
            {
              name: '[code]',
              url: 'https://github.com/ku-nlp/Understanding_the_Prompt_Sensitivity'
            },
          ],
          bibtex: `@inproceedings{liu-chu-2026-understanding,
    title = "Understanding the Prompt Sensitivity",
    author = "Liu, Yang  and
      Chu, Chenhui",
    editor = "Liakata, Maria  and
      Moreira, Viviane P.  and
      Zhang, Jiajun  and
      Jurgens, David",
    booktitle = "Proceedings of the 64th Annual Meeting of the {A}ssociation for {C}omputational {L}inguistics (Volume 1: Long Papers)",
    month = jul,
    year = "2026",
    address = "San Diego, California, United States",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.acl-long.2053/",
    doi = "10.18653/v1/2026.acl-long.2053",
    pages = "44362--44388",
    ISBN = "979-8-89176-390-6"
}`
        },
            {
          id: 'anlp2026-global-values-alignment',
          title: '大規模言語モデルと世界各国の価値観とのアライメント',
          titleExplain: '',
          titleURL: 'https://www.anlp.jp/proceedings/annual_meeting/2026/pdf_dir/B9-12.pdf',
          authers: ['Yang Liu', 'Masahiro Kaneko', 'Chenhui Chu'],
          boldAuther: 'Yang Liu',
          conference: '言語処理学会第32回年次大会 (ANLP2026)',
          tag: '委員特別賞',
          peerReviewed: false,
          resources: []
        },
          {
          id: 'aaai2026-global-human-opinion',
          title: 'On the Alignment of Large Language Models with Global Human Opinion',
          titleExplain: '',
          titleURL: 'https://arxiv.org/abs/2509.01418',
          authers: ['Yang Liu', 'Masahiro Kaneko', 'Chenhui Chu'],
          boldAuther: 'Yang Liu',
          conference: 'AAAI 2026',
          tag: 'Best Paper Award',
          resources: [
            {
              name: '[code]',
              url: 'https://github.com/nlply/global-opinion-alignment'
            },
            {
              name: '[supp]',
              url: '/supplementary/aaai2026-global-human-opinion.pdf'
            },
          ],
          bibtex: `@inproceedings{liu2026alignment,
  title={On the alignment of large language models with global human opinion},
  author={Liu, Yang and Kaneko, Masahiro and Chu, Chenhui},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  volume={40},
  number={44},
  pages={37673--37681},
  year={2026}
}`
        },

          ]
        },
        {
          "year": 2025,
          "papers": [
          {
          id: 'findings-emnlp2025-social-bias-values',
          title: 'Do LLMs Align Human Values Regarding Social Biases? Judging and Explaining Social Biases with LLMs',
          titleExplain: '',
          titleURL: 'https://arxiv.org/abs/2509.13869',
          authers: ['Yang Liu', 'Chenhui Chu'],
          boldAuther: 'Yang Liu',
          conference: 'Findings: EMNLP 2025',
          resources: [
            {
              name: '[code]',
              url: 'https://github.com/ku-nlp/Evaluate-Alignment-HVSB',
              buttonType: 'info'
            },
          ],
          bibtex: `@inproceedings{liu-chu-2025-llms,
    title = "Do {LLM}s Align Human Values Regarding Social Biases? Judging and Explaining Social Biases with {LLM}s",
    author = "Liu, Yang  and
      Chu, Chenhui",
    editor = "Christodoulopoulos, Christos  and
      Chakraborty, Tanmoy  and
      Rose, Carolyn  and
      Peng, Violet",
    booktitle = "Findings of the {A}ssociation for {C}omputational {L}inguistics: {EMNLP} 2025",
    month = nov,
    year = "2025",
    address = "Suzhou, China",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.findings-emnlp.1178/",
    doi = "10.18653/v1/2025.findings-emnlp.1178",
    pages = "21591--21628",
    ISBN = "979-8-89176-335-7"
}`
        },
          {
          id: 'anlp2025-bias-explanations',
          title: 'Generating Explanations of Stereotypical Biases with Large Language Model',
          titleExplain: '',
          titleURL: 'https://www.anlp.jp/proceedings/annual_meeting/2025/pdf_dir/Q5-3.pdf',
          authers: ['Yang Liu', 'Chenhui Chu'],
          boldAuther: 'Yang Liu',
          conference: '言語処理学会第31回年次大会 (ANLP2025)',
          peerReviewed: false,
          resources: []
        },]
      },
      {
        "year": 2024,
        "papers": [{
        id: 'eacl2024-quantifying-stereotypes',
        title: 'Quantifying Stereotypes in Language',
        titleExplain: 'single-authored work',
        titleURL: 'https://arxiv.org/abs/2401.15535',
        authers: ['Yang Liu'],
        boldAuther: 'Yang Liu',
        conference: 'EACL 2024',
        resources: [
          {
            name: '[code]',
            url: 'https://github.com/nlply/quantifying-stereotypes-in-language'
          },
        ],
        bibtex: `@inproceedings{liu2024quantifying,
  title={Quantifying stereotypes in language},
  author={Liu, Yang},
  booktitle={Proceedings of the 18th Conference of the European Chapter of the Association for Computational Linguistics (Volume 1: Long Papers)},
  pages={1223--1240},
  year={2024}
}`
      },
      {
        id: 'aaai2024-robust-bias-evaluation',
        title: 'Robust Evaluation Measures for Evaluating Social Biases in Masked Language Models',
        titleExplain: 'single-authored work',
        titleURL: 'https://arxiv.org/abs/2401.11601',
        authers: ['Yang Liu'],
        boldAuther: 'Yang Liu',
        conference: 'AAAI 2024',
        resources: [
          {
            name: '[code]',
            url: 'https://github.com/nlply/robust-bias-evaluation-measures'
          },
        ],
        bibtex: `@inproceedings{liu2024robust,
  title={Robust evaluation measures for evaluating social biases in masked language models},
  author={Liu, Yang},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  volume={38},
  number={17},
  pages={18707--18715},
  year={2024}
}`
      },]
      },
      {
        "year": 2023,
        "papers": [{
        id: 'icann2023-syntax-aware-nmt',
        title: 'Syntax-Aware Complex-Valued Neural Machine Translation',
        titleExplain: '',
        titleURL: 'https://arxiv.org/pdf/2307.08586.pdf',
        authers: ['Yang Liu', 'Yuexian Hou'],
        boldAuther: 'Yang Liu',
        conference: 'ICANN 2023',
        resources: [],
        bibtex: `@inproceedings{liu2023syntax,
  title={Syntax-aware complex-valued neural machine translation},
  author={Liu, Yang and Hou, Yuexian},
  booktitle={International Conference on Artificial Neural Networks},
  pages={474--485},
  year={2023},
  organization={Springer}
}`
      },
      {
        id: 'findings-eacl2023-qe-humor',
        title: 'Mining Effective Features Using Quantum Entropy for Humor Recognition',
        titleExplain: 'short paper',
        titleURL: 'https://aclanthology.org/2023.findings-eacl.152/',
        authers: ['Yang Liu', 'Yuexian Hou'],
        boldAuther: 'Yang Liu',
        conference: 'Findings: EACL 2023',
        resources: [
          {
            name: '[code]',
            url: 'https://github.com/nlply/EACL2023-QE-Features'
          },
        ],
        bibtex: `@inproceedings{liu2023mining,
  title={Mining effective features using quantum entropy for humor recognition},
  author={Liu, Yang and Hou, Yuexian},
  booktitle={Findings of the Association for Computational Linguistics: EACL 2023},
  pages={2048--2053},
  year={2023}
}`
      }]
      }
    ])


    const publicationCategories = computed(() => {
      // arXiv 预印本单独成组放在最前；其余按是否同行评审分成国际会议和日本国内会议
      const arxivPapers = publications.value.flatMap((group) =>
        group.papers.filter((p) => p.arxiv)
      )

      const peerReviewedGroups = publications.value
        .map((group) => ({
          year: group.year,
          papers: group.papers.filter((p) => !p.arxiv && p.peerReviewed !== false),
        }))
        .filter((group) => group.papers.length > 0)

      const nonPeerReviewedPapers = publications.value.flatMap((group) =>
        group.papers.filter((p) => !p.arxiv && p.peerReviewed === false)
      )

      const categories = []
      if (arxivPapers.length > 0) {
        categories.push({
          label: c.value.pubCategories.arxiv,
          groups: [{ year: null, papers: arxivPapers }],
        })
      }
      if (peerReviewedGroups.length > 0) {
        categories.push({ label: c.value.pubCategories.international, groups: peerReviewedGroups })
      }
      if (nonPeerReviewedPapers.length > 0) {
        categories.push({
          label: c.value.pubCategories.domestic,
          groups: [{ year: null, papers: nonPeerReviewedPapers }],
        })
      }
      return categories
    })

    // 研究地图按 id 引用论文
    const paperById = computed(() =>
      Object.fromEntries(publications.value.flatMap((group) => group.papers).map((paper) => [paper.id, paper]))
    )

    // 默认只显示页面顺序上的前几篇，其余点按钮展开；只剩空的年份组和分类不显示
    const PUB_PREVIEW_COUNT = 5
    const pubsExpanded = ref(false)
    const pubSection = ref(null)
    const totalPapers = computed(() =>
      publicationCategories.value.reduce((n, category) =>
        n + category.groups.reduce((m, group) => m + group.papers.length, 0), 0)
    )
    const visiblePublicationCategories = computed(() => {
      if (pubsExpanded.value) {
        return publicationCategories.value
      }
      let left = PUB_PREVIEW_COUNT
      const categories = []
      for (const category of publicationCategories.value) {
        const groups = []
        for (const group of category.groups) {
          if (left <= 0) break
          const papers = group.papers.slice(0, left)
          left -= papers.length
          groups.push({ ...group, papers })
        }
        if (groups.length > 0) {
          categories.push({ ...category, groups })
        }
      }
      return categories
    })
    const togglePubs = () => {
      pubsExpanded.value = !pubsExpanded.value
      // 收起后页面一下变短，如果 Publications 标题已经滚出视野，就滚回来，免得停在别的栏目
      if (!pubsExpanded.value) {
        nextTick(() => {
          if (pubSection.value && pubSection.value.getBoundingClientRect().top < 0) {
            pubSection.value.scrollIntoView({ behavior: 'smooth', block: 'start' })
          }
        })
      }
    }

    const openBibs = ref({})
    const copiedBib = ref('')
    const toggleBib = (id) => {
      openBibs.value[id] = !openBibs.value[id]
    }
    const copyBib = async (text, id) => {
      try {
        await navigator.clipboard.writeText(text)
      } catch (e) {
        const ta = document.createElement('textarea')
        ta.value = text
        document.body.appendChild(ta)
        ta.select()
        document.execCommand('copy')
        document.body.removeChild(ta)
      }
      copiedBib.value = id
      setTimeout(() => {
        if (copiedBib.value === id) copiedBib.value = ''
      }, 1500)
    }

    const getPaperThumbStyle = (paper) => {
      if (!paper?.id) {
        return {}
      }
      return {
        '--paper-thumb-png': `url('/paper-backgrounds/${paper.id}.png')`,
        '--paper-thumb-jpg': `url('/paper-backgrounds/${paper.id}.jpg')`,
      }
    }
    const formatResourceName = (name) => {
      if (!name) return ''
      const trimmed = name.trim()
      if (trimmed.startsWith('[') && trimmed.endsWith(']')) {
        return trimmed.slice(1, -1).toLowerCase()
      }
      return trimmed.toLowerCase()
    }
    const isBestPaper = (tag) => {
      return typeof tag === 'string' && tag.toLowerCase().includes('best paper')
    }
    // 审稿服务：会议显示成标签，研讨会单列
    const REVIEW_CONFERENCES = ['ARR', 'AAAI', 'NeurIPS', 'ICML', 'ICLR', 'NLPCC']
    const REVIEW_WORKSHOPS = ['LASS @ CIKM 2026', 'PlurVA-LLM @ AACL-IJCNLP 2026']
    return {
      c,
      REVIEW_CONFERENCES,
      REVIEW_WORKSHOPS,
      posts,
      publications,
      publicationCategories,
      paperById,
      PUB_PREVIEW_COUNT,
      pubsExpanded,
      pubSection,
      totalPapers,
      visiblePublicationCategories,
      togglePubs,
      openBibs,
      copiedBib,
      toggleBib,
      copyBib,
      getPaperThumbStyle,
      formatResourceName,
      isBestPaper,
      pdf() {
        window.open('/resume.pdf');
      },
      github() {
        window.open(`https://github.com/nlply`);
      },
      twitter() {
        window.open(`https://x.com/yangliu_nlp`);
      },
      googlscholar() {
        window.open(`https://scholar.google.com/citations?hl=en&user=8svPv7QAAAAJ&view_op=list_works&gmla=ALUCkoUyN0DPZ0Av4nLTqGPmW-tc8_h0aBvMoVJFI4fBECvN7TVTHYQzzyXBl8mki90dUXvlCHAhgBvAwij_FCRS`);
      },
      linkedin() {
        window.open(`https://www.linkedin.com/in/yang-liu-491846322/`);
      },
    }
  }
})

</script>

<style scoped>
/* ---------- Header ---------- */

.profile-header {
  display: grid;
  grid-template-columns: 190px 1fr;
  column-gap: 40px;
  align-items: center;
  margin-bottom: 40px;
}

.avatar {
  width: 190px;
  height: 190px;
  object-fit: cover;
  border-radius: 14px;
  box-shadow: var(--avatar-shadow);
  display: block;
}

.identity {
  min-width: 0;
}

.name {
  font-size: 34px;
  font-weight: 700;
  line-height: 1.2;
  margin: 0 0 12px;
  letter-spacing: -0.01em;
  color: var(--fg-strong);
}

.position + .position {
  margin-top: 10px;
}

.role {
  margin: 0;
  color: var(--fg-strong);
  font-size: 16.5px;
  font-weight: 500;
  line-height: 1.45;
}

.affiliation {
  margin: 0;
  color: var(--fg-muted);
  font-size: 14.5px;
  line-height: 1.45;
}

.social-row {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 18px;
}

/* 图标默认用 currentColor 填充，这里给每个链接设品牌色 */
.social-link {
  display: inline-flex;
  cursor: pointer;
  transition: opacity 0.15s, transform 0.15s;
}

.social-link:hover,
.social-link:focus-visible {
  opacity: 0.8;
  transform: translateY(-2px);
}

.social-link--email { color: #ea4335; }
.social-link--scholar { color: #4285f4; }
.social-link--cv { color: #356db7; }
.social-link--github { color: var(--brand-github); }
.social-link--x { color: var(--fg-strong); }
.social-link--linkedin { color: #0077b5; }

/* ---------- Bio ---------- */

.bio {
  margin: 0;
  line-height: 1.75;
  color: var(--fg);
}

/* ---------- Collaboration call-out ---------- */

.collab-note {
  margin: 20px 0 0;
  padding: 14px 18px;
  border: 1px solid var(--collab-border);
  border-left: 4px solid var(--link);
  border-radius: 10px;
  background: var(--collab-bg);
  color: var(--fg);
}

.collab-text {
  margin: 0;
}

.collab-link {
  color: var(--link);
  font-weight: 600;
  text-decoration: none;
}

.collab-link:hover {
  text-decoration: underline;
}

.collab-policy {
  margin: 8px 0 0;
  font-weight: 600;
}

/* ---------- Sections ---------- */

.section {
  margin-top: 48px;
}

/* 标题：左边一小条强调色，右边一条细线延伸到行尾 */
.section-title {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 21px;
  font-weight: 700;
  line-height: 1.3;
  color: var(--fg-strong);
  margin: 0 0 18px;
  letter-spacing: -0.005em;
}

.section-title::before {
  content: '';
  flex: none;
  width: 4px;
  height: 1em;
  border-radius: 2px;
  background: var(--link);
}

.section-title::after {
  content: '';
  flex: 1;
  height: 1px;
  margin-left: 6px;
  background: var(--border);
}

/* 小标题保留原来的大小写（arXiv 不能变成 ARXIV） */
.section-subtitle {
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.02em;
  color: var(--fg-muted);
  margin: 28px 0 10px;
}

.section-subtitle:first-of-type {
  margin-top: 0;
}

.plain-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

/* ---------- News ---------- */

.news-list .news-item {
  display: grid;
  grid-template-columns: 110px 1fr;
  gap: 12px;
  padding: 4px 0;
  align-items: baseline;
}

.news-date {
  color: var(--fg-muted);
  font-variant-numeric: tabular-nums;
  font-size: 14px;
}

.news-body {
  color: var(--fg);
}

.news-link {
  color: var(--link);
  text-decoration: none;
}

.news-link:hover {
  text-decoration: underline;
}

.news-note {
  color: var(--fg-muted);
}

/* ---------- Research ---------- */

.research-list {
  padding-left: 22px;
  margin: 8px 0 0;
}

.research-list li {
  margin-bottom: 6px;
}

/* ---------- Awards ---------- */

.award-list li {
  position: relative;
  padding: 4px 0 4px 20px;
}

.award-list li::before {
  content: '';
  position: absolute;
  left: 4px;
  /* 对准第一行文字的中线：上内边距 + 半个行高 - 半个圆点 */
  top: calc(4px + 0.825em - 3.5px);
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--tag-best-icon);
}

/* ---------- Publications ---------- */

.pub-group {
  margin-bottom: 6px;
}

.pub-year {
  display: inline-block;
  margin: 14px 0 4px;
  padding: 1px 10px;
  font-size: 13px;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  color: var(--fg-muted);
  background: var(--chip-bg);
  border-radius: 999px;
}

.pub-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

/* 每篇论文是一块，鼠标移上去整块浅浅地亮起来；负外边距让底色比文字宽一圈，但内容仍和标题对齐 */
.pub-item {
  display: grid;
  grid-template-columns: 150px 1fr;
  gap: 20px;
  margin: 0 -14px;
  padding: 14px;
  border-radius: 12px;
  transition: background-color 0.15s;
}

.pub-item:hover {
  background: var(--bg-hover);
}

.pub-thumb {
  width: 150px;
  height: 100px;
  border-radius: 8px;
  background-color: var(--bg-thumb);
  background-image: var(--paper-thumb-png, none), var(--paper-thumb-jpg, none);
  background-size: cover, cover;
  background-position: center, center;
  background-repeat: no-repeat, no-repeat;
  border: 1px solid var(--thumb-border);
}

.pub-text {
  min-width: 0;
}

.pub-title {
  display: block;
  color: var(--fg-strong);
  font-size: 16.5px;
  font-weight: 650;
  text-decoration: none;
  line-height: 1.4;
  margin-bottom: 4px;
  transition: color 0.15s;
}

.pub-title:hover {
  color: var(--link);
}

.pub-title--plain {
  color: var(--fg);
}

.pub-authors {
  font-size: 15px;
  color: var(--fg);
  line-height: 1.4;
  margin-bottom: 2px;
}

.pub-authors .is-me {
  font-weight: 600;
}

.author-note {
  color: var(--fg-muted);
  font-style: italic;
  font-size: 14px;
}

.pub-venue {
  font-size: 15px;
  color: var(--fg);
  line-height: 1.4;
  margin-bottom: 4px;
}

.pub-venue em {
  font-style: italic;
}

.pub-tag {
  display: inline-block;
  margin-left: 8px;
  padding: 0 9px;
  font-size: 12px;
  font-weight: 600;
  color: var(--tag-fg);
  background: var(--tag-bg);
  border: 1px solid var(--tag-border);
  border-radius: 999px;
  letter-spacing: 0.2px;
  vertical-align: 1px;
}

.pub-tag--best {
  color: var(--tag-best-fg);
  background: var(--tag-best-bg);
  border-color: var(--tag-best-border);
}

.pub-tag--best::before {
  content: '★ ';
  color: var(--tag-best-icon);
}

/* code / supp / BibTex 做成小胶囊按钮 */
.pub-resources {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-top: 8px;
}

.pub-resource {
  padding: 1px 11px;
  font-size: 12.5px;
  font-weight: 500;
  line-height: 1.6;
  color: var(--link);
  text-decoration: none;
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 999px;
  cursor: pointer;
  transition: border-color 0.15s, background-color 0.15s;
}

.pub-resource:hover,
.pub-resource:focus-visible,
.pub-resource.is-open {
  border-color: var(--link);
  background: var(--link-soft);
}

.pub-bibtex {
  position: relative;
  margin-top: 10px;
  padding: 10px 12px;
  padding-right: 64px;
  background: var(--bg-thumb);
  border: 1px solid var(--border-soft);
  border-radius: 8px;
}

.pub-bibtex-text {
  margin: 0;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", monospace;
  font-size: 12.5px;
  line-height: 1.55;
  color: var(--fg);
  white-space: pre-wrap;
  word-break: break-word;
}

.pub-toggle {
  display: flex;
  align-items: center;
  gap: 6px;
  width: fit-content;
  margin: 18px auto 0;
  padding: 6px 18px;
  font-family: inherit;
  font-size: 14px;
  font-weight: 500;
  line-height: 1.5;
  color: var(--link);
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 999px;
  cursor: pointer;
  transition: border-color 0.15s, background-color 0.15s;
}

.pub-toggle:hover,
.pub-toggle:focus-visible {
  border-color: var(--link);
  background: var(--link-soft);
}

.pub-toggle-icon {
  display: inline-block;
  transition: transform 0.2s;
}

.pub-toggle-icon.is-open {
  transform: rotate(180deg);
}

.pub-bibtex-copy {
  position: absolute;
  top: 8px;
  right: 8px;
  padding: 2px 10px;
  font-size: 12px;
  font-family: inherit;
  color: var(--link);
  background: transparent;
  border: 1px solid var(--border);
  border-radius: 3px;
  cursor: pointer;
  line-height: 1.4;
}

.pub-bibtex-copy:hover {
  background: var(--border-soft);
}

/* ---------- Blog ---------- */

.blog-list .blog-item {
  display: grid;
  grid-template-columns: 110px 1fr;
  gap: 12px;
  padding: 4px 0;
  align-items: baseline;
}

.blog-date {
  color: var(--fg-muted);
  font-variant-numeric: tabular-nums;
  font-size: 14px;
}

.blog-link {
  color: var(--link);
  text-decoration: none;
}

.blog-link:hover {
  text-decoration: underline;
}

.blog-draft {
  margin-left: 8px;
  padding: 0 6px;
  font-size: 12px;
  color: var(--fg-muted);
  border: 1px dashed var(--sep);
  border-radius: 3px;
}

/* ---------- Experience ---------- */

/* 时间线：竖线串起圆点，最新的一段是实心点 */
.exp-item {
  position: relative;
  display: flex;
  flex-direction: column;
  margin-left: 6px;
  padding: 0 0 22px 26px;
  border-left: 2px solid var(--border);
}

.exp-item:last-child {
  padding-bottom: 0;
  border-left-color: transparent;
}

.exp-item::before {
  content: '';
  position: absolute;
  left: -8px;
  top: 4px;
  width: 14px;
  height: 14px;
  box-sizing: border-box;
  border-radius: 50%;
  border: 2px solid var(--link);
  background: var(--bg);
}

.exp-item:first-child::before {
  background: var(--link);
}

.exp-date {
  font-size: 13px;
  line-height: 1.6;
  color: var(--fg-muted);
  font-variant-numeric: tabular-nums;
}

.exp-role {
  font-weight: 600;
  color: var(--fg-strong);
  line-height: 1.5;
}

.exp-desc {
  color: var(--fg-muted);
  font-size: 15px;
  line-height: 1.55;
}

/* ---------- Skills / Links / Reviewing / Resources ---------- */

.skill-row {
  display: grid;
  grid-template-columns: 130px 1fr;
  gap: 12px;
  align-items: baseline;
}

.skill-row + .skill-row {
  margin-top: 12px;
}

.skill-label {
  font-size: 14px;
  font-weight: 600;
  color: var(--fg-muted);
}

.chip-list {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.chip {
  padding: 2px 12px;
  font-size: 14px;
  line-height: 1.6;
  color: var(--fg);
  background: var(--chip-bg);
  border: 1px solid var(--chip-border);
  border-radius: 999px;
}

/* 链接和审稿并排两栏，窄屏改回一栏；链接内容短，右边审稿多分一点宽度，让会议标签排成一行 */
.section-pair {
  display: grid;
  grid-template-columns: minmax(0, 4fr) minmax(0, 5fr);
  column-gap: 40px;
}

.link-list li,
.reviewer-list li {
  padding: 3px 0;
}

.link-label {
  color: var(--fg-muted);
}

.reviewer-list {
  color: var(--fg);
}

/* 常用资源排成多列，链接后带一个小箭头表示外链 */
.resource-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 4px 24px;
}

.resource-list li {
  padding: 3px 0;
}

.resource-list .text-link::after {
  content: ' ↗';
  font-size: 0.85em;
  color: var(--fg-faint);
}

.text-link {
  color: var(--link);
  text-decoration: none;
}

.text-link:hover {
  text-decoration: underline;
}

/* ---------- Footer ---------- */

.footer {
  margin-top: 60px;
  padding-top: 24px;
  border-top: 1px solid var(--border);
  text-align: center;
  color: var(--fg-faint);
  font-size: 13px;
}

/* ---------- Responsive ---------- */

@media (max-width: 720px) {
  .profile-header {
    grid-template-columns: 1fr;
    text-align: center;
    row-gap: 20px;
    justify-items: center;
    margin-bottom: 32px;
  }

  .avatar {
    width: 150px;
    height: 150px;
  }

  .identity {
    width: 100%;
  }

  .name {
    font-size: 28px;
  }

  .social-row {
    justify-content: center;
  }

  .section {
    margin-top: 40px;
  }

  .section-title {
    font-size: 19px;
  }

  .pub-item {
    grid-template-columns: 1fr;
    gap: 12px;
    margin: 0 -10px;
    padding: 12px 10px;
  }

  .pub-thumb {
    width: 100%;
    height: 150px;
  }

  .news-list .news-item,
  .blog-list .blog-item {
    grid-template-columns: 1fr;
    gap: 2px;
  }

  .skill-row {
    grid-template-columns: 1fr;
    gap: 8px;
  }

  .section-pair {
    grid-template-columns: minmax(0, 1fr);
  }
}
</style>
