---
title: "Cross-Provider RAG Recommender"
weight: 4
context: "Workera needed a production system to sync courses, data, and metadata across various content providers (Udemy, Udacity, Coursera, DataCamp, etc.)."
deliverable: "Built a Retrieval-Augmented Generation (RAG) pipeline and recommender system."
challenge: "Closing assessed skill gaps requires matching users with the exactly right content from diverse, siloed catalogs, demanding a unified data pipeline and intelligent recommendation engine."
solution:
  - "**Production System:** Built the RAG pipeline syncing data across multiple providers."
  - "**Skill Gap Closing:** Powered a recommender that automatically closes assessed skill gaps with the right content from each client's available catalog."
html_diagram: |
  <div class="bg-kortex-paper border border-kortex-rule rounded-lg p-4 sm:p-6 md:p-8">
    <div class="flex flex-col lg:flex-row items-stretch lg:items-center gap-5 lg:gap-6">
      
      <!-- Extraction Pipeline (Left) -->
      <div class="flex-1 w-full border border-kortex-rule bg-kortex-cream rounded-lg p-4 sm:p-6 relative flex flex-col">
        <h3 class="font-display font-normal mb-6 text-center text-xl tracking-[-0.02em] text-kortex-ink">RAG Pipeline</h3>
        <div class="flex flex-col gap-4 flex-grow justify-between">
          <!-- Sources -->
          <div class="grid grid-cols-3 gap-2 text-xs text-center">
              <div class="bg-kortex-paper border border-kortex-rule rounded-md px-2 py-2.5">
                  <span class="text-kortex-ink font-medium">Udemy</span>
              </div>
              <div class="bg-kortex-paper border border-kortex-rule rounded-md px-2 py-2.5">
                  <span class="text-kortex-ink font-medium">Coursera</span>
              </div>
              <div class="bg-kortex-paper border border-kortex-rule rounded-md px-2 py-2.5">
                  <span class="text-kortex-ink font-medium">DataCamp</span>
              </div>
          </div>
          
          <!-- Down Arrow -->
          <div class="flex justify-center text-kortex-terracotta">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"></path></svg>
          </div>
          
          <!-- Ingestion -->
          <div class="bg-kortex-paper border border-kortex-terracotta rounded-md p-4 text-center hover:border-kortex-clay transition-colors">
              <span class="text-kortex-clay font-semibold">Ingest & Extract Metadata</span>
          </div>
          
          <!-- Down Arrow -->
          <div class="flex justify-center text-kortex-terracotta">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"></path></svg>
          </div>

          <!-- Vector DB -->
          <div class="bg-kortex-paper border border-kortex-rule rounded-md p-4 text-center relative flex items-center justify-center gap-3">
              <svg class="w-5 h-5 shrink-0 text-kortex-terracotta" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 7v10c0 2.21 3.582 4 8 4s8-1.79 8-4V7M4 7c0 2.21 3.582 4 8 4s8-1.79 8-4M4 7c0-2.21 3.582-4 8-4s8 1.79 8 4m0 5c0 2.21-3.582 4-8 4s-8-1.79-8-4"></path></svg>
              <span class="text-kortex-ink font-semibold">Vector Database</span>
          </div>
        </div>
      </div>

      <!-- Connection Arrow (Mobile: Downward) -->
      <div class="flex lg:hidden flex-col items-center justify-center gap-1 text-kortex-terracotta py-1">
          <div class="font-mono text-xs uppercase tracking-[0.14em] text-kortex-umber font-semibold">Query</div>
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"></path></svg>
      </div>

      <!-- Connection Arrow (Desktop: Rightward) -->
      <div class="hidden lg:flex flex-col items-center justify-center gap-2 text-kortex-terracotta shrink-0 px-1">
          <div class="font-mono text-xs uppercase tracking-[0.14em] text-kortex-umber font-semibold">Query</div>
          <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"></path></svg>
      </div>

      <!-- Recommender System (Right) -->
      <div class="flex-1 w-full border border-kortex-rule bg-kortex-cream rounded-lg p-4 sm:p-6 relative flex flex-col">
        <h3 class="font-display font-normal mb-6 text-center text-xl tracking-[-0.02em] text-kortex-ink">Recommender Engine</h3>
        <div class="flex flex-col gap-4 flex-grow justify-between">
          
          <!-- User Input -->
          <div class="bg-kortex-paper border border-kortex-rule rounded-md p-4 text-center">
              <span class="text-kortex-ink font-medium">User Skill Gap Assessment</span>
          </div>
          
          <!-- Down Arrow -->
          <div class="flex justify-center text-kortex-terracotta">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"></path></svg>
          </div>

          <!-- Semantic Search -->
          <div class="bg-kortex-paper border border-kortex-terracotta rounded-md p-4 text-center hover:border-kortex-clay transition-colors">
              <span class="text-kortex-clay font-semibold">Semantic Search & Match</span>
          </div>
          
          <!-- Down Arrow -->
          <div class="flex justify-center text-kortex-terracotta">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"></path></svg>
          </div>

          <!-- Goal -->
          <div class="bg-kortex-paper border border-kortex-rule rounded-md p-4 text-center flex items-center justify-center gap-3">
              <svg class="w-5 h-5 shrink-0 text-kortex-terracotta" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
              <span class="text-kortex-ink font-semibold">Close Skill Gaps</span>
          </div>
        </div>
      </div>
      
    </div>
  </div>
---
