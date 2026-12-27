---
title: "Publications"
permalink: /publications/
author_profile: true
---

---
layout: page
title: "Publications"
permalink: /publications/
subtitle: "Research contributions from Dr. Dharminder Pathak's Gossypium Research Group"
---

<style>
  :root {
    --primary-color: #2e5a44;
    --primary-light: #f4f7f4;
    --accent-blue: #3b7a9e;
    --accent-light: #e8f1f5;
    --sage-green: #5a8266;
    --cream-bg: #faf9f6;
    --text-dark: #2c3531;
    --text-muted: #5c6861;
    --border-color: #e2ebd9;
    --card-shadow: 0 4px 12px rgba(90, 130, 102, 0.06);
  }

  .publications-container {
    font-family: 'Segoe UI', -apple-system, BlinkMacSystemFont, Roboto, Helvetica, Arial, sans-serif;
    color: var(--text-dark);
    max-width: 1100px;
    margin: 0 auto;
    padding: 20px 15px;
    background: var(--cream-bg);
  }

  .group-header {
    text-align: center;
    margin-bottom: 40px;
    padding-bottom: 25px;
    border-bottom: 1px solid var(--border-color);
  }

  .group-header h1 {
    font-size: 2.2rem;
    color: var(--primary-color);
    font-weight: 700;
    margin-bottom: 8px;
  }

  .group-header p {
    font-size: 1.1rem;
    color: var(--text-muted);
    font-style: italic;
  }

  /* Quick filter / anchor navigation */
  .category-nav {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 12px;
    margin-bottom: 35px;
  }

  .category-nav a {
    background: #ffffff;
    color: var(--sage-green);
    padding: 8px 18px;
    border-radius: 20px;
    font-size: 0.9rem;
    font-weight: 500;
    text-decoration: none;
    border: 1px solid var(--border-color);
    transition: all 0.25s ease;
  }

  .category-nav a:hover {
    background: var(--primary-color);
    color: #ffffff;
    border-color: var(--primary-color);
    box-shadow: 0 3px 8px rgba(46, 90, 68, 0.15);
  }

  /* Section Heading */
  .section-title {
    font-size: 1.6rem;
    color: var(--primary-color);
    border-bottom: 2px solid var(--sage-green);
    padding-bottom: 8px;
    margin-top: 45px;
    margin-bottom: 25px;
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .section-title span {
    font-size: 0.95rem;
    background: var(--primary-light);
    color: var(--primary-color);
    padding: 3px 10px;
    border-radius: 12px;
    font-weight: 600;
    border: 1px solid var(--border-color);
  }

  /* Year Subheading */
  .year-divider {
    font-size: 1.25rem;
    color: var(--sage-green);
    font-weight: 700;
    margin: 30px 0 15px 0;
    display: flex;
    align-items: center;
    gap: 15px;
  }

  .year-divider::after {
    content: "";
    flex-grow: 1;
    height: 1px;
    background: repeating-linear-gradient(90deg, var(--border-color), var(--border-color) 4px, transparent 4px, transparent 8px);
  }

  /* Publication item */
  .pub-card {
    background: #ffffff;
    border-left: 4px solid var(--sage-green);
    border-radius: 4px 8px 8px 4px;
    padding: 18px 22px;
    margin-bottom: 16px;
    box-shadow: var(--card-shadow);
    transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
    border-top: 1px solid rgba(226, 235, 217, 0.4);
    border-right: 1px solid rgba(226, 235, 217, 0.4);
    border-bottom: 1px solid rgba(226, 235, 217, 0.4);
  }

  .pub-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 16px rgba(46, 90, 68, 0.1);
    border-left-color: var(--primary-color);
  }

  .pub-title {
    font-size: 1.05rem;
    font-weight: 600;
    line-height: 1.45;
    color: var(--text-dark);
    margin: 0 0 8px 0;
  }

  .pub-authors {
    font-size: 0.92rem;
    color: var(--text-muted);
    margin-bottom: 6px;
    line-height: 1.4;
  }

  .pub-authors strong {
    color: var(--primary-color);
    font-weight: 600;
  }

  .pub-meta {
    font-size: 0.88rem;
    color: #555;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 12px;
    margin-bottom: 8px;
  }

  .pub-journal {
    font-style: italic;
    color: #2b573e;
    font-weight: 500;
  }

  .pub-details {
    color: #666;
  }

  .pub-badge {
    background: var(--accent-light);
    color: var(--accent-blue);
    padding: 2px 8px;
    border-radius: 4px;
    font-size: 0.78rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  .pub-links {
    margin-top: 8px;
    display: flex;
    gap: 12px;
  }

  .btn-doi {
    font-size: 0.82rem;
    font-weight: 600;
    color: var(--accent-blue);
    text-decoration: none;
    display: inline-flex;
    align-items: center;
    gap: 5px;
    padding: 3px 10px;
    background: var(--accent-light);
    border-radius: 4px;
    border: 1px solid rgba(59, 122, 158, 0.2);
    transition: all 0.2s;
  }

  .btn-doi:hover {
    background: var(--accent-blue);
    color: #ffffff;
  }

  .btn-verify {
    font-size: 0.82rem;
    font-weight: 500;
    color: #a07818;
    background: #fdf8e8;
    border: 1px solid #e9d18c;
    padding: 3px 10px;
    border-radius: 4px;
    display: inline-flex;
    align-items: center;
    gap: 4px;
  }

  @media (max-width: 768px) {
    .group-header h1 { font-size: 1.7rem; }
    .section-title { font-size: 1.35rem; }
    .pub-card { padding: 14px 16px; }
    .pub-title { font-size: 0.98rem; }
    .category-nav { gap: 8px; }
    .category-nav a { padding: 6px 12px; font-size: 0.82rem; }
  }
</style>

<div class="publications-container">

  <div class="group-header">
    <h1>Dr. Dharminder Pathak’s Gossypium Research Group</h1>
    <p>Department of Plant Breeding and Genetics, Punjab Agricultural University (PAU), Ludhiana, India</p>
  </div>

  <div class="category-nav">
    <a href="#research-articles">Research Articles (46)</a>
    <a href="#review-articles">Review Articles (4)</a>
    <a href="#book-chapters">Book Chapters (7)</a>
    <a href="#books">Books (3)</a>
    <a href="#conference-proceedings">Conference & Abstracts (4)</a>
  </div>

  <!-- ================= RESEARCH ARTICLES ================= -->
  <h2 id="research-articles" class="section-title">Research Articles <span>46 Entries</span></h2>

  <div class="year-divider">2026</div>

  <div class="pub-card">
    <h3 class="pub-title">PBD 88: A High-Yielding, Desi Cotton Variety (Gossypium arboreum) for the Irrigated Zones of North India</h3>
    <div class="pub-authors">Paramjit Singh, Vineet Kumar, Gomti Grover, <strong>Dharminder Pathak</strong>, et al.</div>
    <div class="pub-meta">
      <span class="pub-journal">Indian Journal of Genetics and Plant Breeding</span>
      <span class="pub-details">Vol. 86 (In Press)</span>
      <span class="pub-badge">Peer-Reviewed</span>
    </div>
    <div class="pub-links">
      <a href="https://doi.org/10.1007/s44489-026-00052-x" class="btn-doi" target="_blank">DOI: 10.1007/s44489-026-00052-x</a>
    </div>
  </div>

  <div class="pub-card">
    <h3 class="pub-title">Identification of Meloidogyne incognita resistance QTLs in interspecific cotton populations</h3>
    <div class="pub-authors">Sukhpreet Kaur, <strong>Dharminder Pathak</strong>, et al.</div>
    <div class="pub-meta">
      <span class="pub-journal">Frontiers in Plant Science</span>
      <span class="pub-details">17: 104239</span>
      <span class="pub-badge">International</span>
    </div>
    <div class="pub-links">
      <a href="https://doi.org/10.3389/fpls.2026.104239" class="btn-doi" target="_blank">DOI: 10.3389/fpls.2026.104239</a>
    </div>
  </div>

  <div class="year-divider">2025</div>

  <div class="pub-card">
    <h3 class="pub-title">Introgression and Mapping of Cotton Leaf Curl Disease Resistance from Wild Gossypium armourianum Kearney into Upland Cotton (G. hirsutum)</h3>
    <div class="pub-authors"><strong>Dharminder Pathak</strong>, Pankaj Rathore, Harpreet Kaur, Bhupinder Singh, Harish Kumar, Akhtar Ali, Sunayana Punia, P. S. Sekhon, Kuldeep Singh</div>
    <div class="pub-meta">
      <span class="pub-journal">Plant Disease</span>
      <span class="pub-details">Vol. 109, No. 3, pp. 554–557</span>
      <span class="pub-badge">APS Journal</span>
    </div>
    <div class="pub-links">
      <a href="https://doi.org/10.1094/PDIS-08-24-1645-SC" class="btn-doi" target="_blank">DOI: 10.1094/PDIS-08-24-1645-SC</a>
    </div>
  </div>

  <div class="pub-card">
    <h3 class="pub-title">Technology Gap in Adopting Recommended Cultural Practices of Cotton</h3>
    <div class="pub-authors">Sunnyrudh Singh, Anil Sharma, <strong>Dharminder Pathak</strong></div>
    <div class="pub-meta">
      <span class="pub-journal">Agriculture Association of Textile Chemical and Critical Reviews</span>
      <span class="pub-details">Vol. 13, No. 3, pp. 409–411</span>
      <span class="pub-badge">Research Note</span>
    </div>
    <div class="pub-links">
      <a href="https://doi.org/10.21276/AATCCReview.2025.13.03.409" class="btn-doi" target="_blank">DOI: 10.21276/AATCCReview.2025.13.03.409</a>
    </div>
  </div>

  <div class="year-divider">2024</div>

  <div class="pub-card">
    <h3 class="pub-title">Genetic analysis and molecular validation of gene conferring petal spot phenotype in interspecific crosses of cotton</h3>
    <div class="pub-authors">Salil Jindal, <strong>Dharminder Pathak</strong>, Pankaj Rathore, Tanvir Dutt</div>
    <div class="pub-meta">
      <span class="pub-journal">Heliyon</span>
      <span class="pub-details">Vol. 10, No. 10, e30612</span>
      <span class="pub-badge">Cell Press</span>
    </div>
    <div class="pub-links">
      <a href="https://doi.org/10.1016/j.heliyon.2024.e30612" class="btn-doi" target="_blank">DOI: 10.1016/j.heliyon.2024.e30612</a>
    </div>
  </div>

  <div class="pub-card">
    <h3 class="pub-title">Morphological, cytological, and molecular characterization of interspecific cotton hybrids derived from Gossypium hirsutum and G. arboreum crosses</h3>
    <div class="pub-authors">Suruchi Vij, <strong>Dharminder Pathak</strong>, Pankaj Rathore, Dharminder Bhatia, Harpreet Kaur, Akhtar Ali</div>
    <div class="pub-meta">
      <span class="pub-journal">Genetic Resources and Crop Evolution</span>
      <span class="pub-details">Vol. 71, No. 8, pp. 3125–3142</span>
      <span class="pub-badge">Springer</span>
    </div>
    <div class="pub-links">
      <a href="https://doi.org/10.1007/s10722-024-01962-z" class="btn-doi" target="_blank">DOI: 10.1007/s10722-024-01962-z</a>
    </div>
  </div>

  <div class="pub-card">
    <h3 class="pub-title">Correction: Morphological, cytological, and molecular characterization of interspecific cotton hybrids derived from Gossypium hirsutum and G. arboreum crosses</h3>
    <div class="pub-authors">Suruchi Vij, <strong>Dharminder Pathak</strong>, Pankaj Rathore, Dharminder Bhatia, Harpreet Kaur, Akhtar Ali</div>
    <div class="pub-meta">
      <span class="pub-journal">Genetic Resources and Crop Evolution</span>
      <span class="pub-details">Vol. 71, No. 8, p. 3143</span>
      <span class="pub-badge">Correction</span>
    </div>
    <div class="pub-links">
      <a href="https://doi.org/10.1007/s10722-024-02012-4" class="btn-doi" target="_blank">DOI: 10.1007/s10722-024-02012-4</a>
    </div>
  </div>

  <div class="year-divider">2022</div>

  <div class="pub-card">
    <h3 class="pub-title">Molecular mapping of CLCuD resistance introgressed from synthetic cotton polyploid in upland cotton</h3>
    <div class="pub-authors">Suruchi Vij, <strong>Dharminder Pathak</strong>, Pankaj Rathore, Harish Kumar, P. S. Sekhon, Dharminder Bhatia, Parveen Chhuneja, Kuldeep Singh</div>
    <div class="pub-meta">
      <span class="pub-journal">Journal of Genetics</span>
      <span class="pub-details">Vol. 101, No. 2, p. 42</span>
      <span class="pub-badge">Springer / Indian Acad Sci</span>
    </div>
    <div class="pub-links">
      <a href="https://doi.org/10.1007/s12041-022-01379-6" class="btn-doi" target="_blank">DOI: 10.1007/s12041-022-01379-6</a>
    </div>
  </div>

  <div class="pub-card">
    <h3 class="pub-title">Inheritance and molecular tagging of genes introgressed from Gossypium arboreum to G. hirsutum for leafhopper tolerance</h3>
    <div class="pub-authors">Salil Jindal, <strong>Dharminder Pathak</strong>, Suneet Pandher, Pankaj Rathore, Dharminder Bhatia, Harpreet Kaur</div>
    <div class="pub-meta">
      <span class="pub-journal">Journal of Genetics</span>
      <span
