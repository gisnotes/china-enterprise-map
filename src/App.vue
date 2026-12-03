<template>
  <div ref="appShellRef" class="app-shell" :class="{ 'is-sidebar-collapsed': sidebarCollapsed }">
    <div
      v-if="mobileSheetOpen"
      class="mobile-backdrop"
      @click="mobileSheetOpen = false"
    ></div>

    <aside class="sidebar" :class="{ 'is-mobile-open': mobileSheetOpen }">
      <!-- 一级顶栏：4 数据源标签页（支持后续扩展自动横向滚动） -->
      <el-tabs v-model="activeDataset" class="dataset-el-tabs" stretch>
        <el-tab-pane
          v-for="opt in datasetTabOptions"
          :key="opt.value"
          :label="opt.label"
          :name="opt.value"
        />
      </el-tabs>

      <header
        class="sidebar-header"
        :class="`is-accent-${activeDataset}`"
      >
        <div class="sidebar-header-top">
          <div>
            <h1>中国重点企业空间分布</h1>
            <p class="subtitle">{{ headerSubtitle }}</p>
          </div>
          <el-button
            class="mobile-close-btn"
            text
            circle
            size="small"
            aria-label="收起榜单"
            @click="mobileSheetOpen = false"
          >
            ✕
          </el-button>
        </div>

        <div v-if="activeDataset === 'top500'" class="stats-grid">
          <div class="stat-card">
            <span class="stat-label">企业数</span>
            <strong>{{ allTop500Features.length || '--' }}</strong>
          </div>
          <div class="stat-card">
            <span class="stat-label">城市数</span>
            <strong>{{ top500CityCount }}</strong>
          </div>
          <div class="stat-card">
            <span class="stat-label">营收(万亿)</span>
            <strong>{{ totalRevenueTrillion }}</strong>
          </div>
        </div>

        <div v-else-if="activeDataset === 'sasac'" class="stats-grid">
          <div class="stat-card">
            <span class="stat-label">央企数</span>
            <strong>{{ allSasacFeatures.length || '--' }}</strong>
          </div>
          <div class="stat-card">
            <span class="stat-label">城市数</span>
            <strong>{{ sasacCityCount }}</strong>
          </div>
          <div class="stat-card">
            <span class="stat-label">行业大类</span>
            <strong>{{ sasacIndustryCount }}</strong>
          </div>
        </div>

        <div v-else-if="activeDataset === 'geoinfo'" class="stats-grid">
          <div class="stat-card">
            <span class="stat-label">百强数</span>
            <strong>{{ allGeoinfoFeatures.length || '--' }}</strong>
          </div>
          <div class="stat-card">
            <span class="stat-label">城市数</span>
            <strong>{{ geoinfoCityCount }}</strong>
          </div>
          <div class="stat-card">
            <span class="stat-label">省级地区</span>
            <strong>{{ geoinfoProvinceCount }}</strong>
          </div>
        </div>

        <div v-else class="stats-grid">
          <div class="stat-card">
            <span class="stat-label">样本数</span>
            <strong>{{ allWebgisFeatures.length || '--' }}</strong>
          </div>
          <div class="stat-card">
            <span class="stat-label">城市数</span>
            <strong>{{ webgisCityFieldCount }}</strong>
          </div>
          <div class="stat-card">
            <span class="stat-label">郑州关联</span>
            <strong>{{ webgisZhengzhouCount }}</strong>
          </div>
        </div>
      </header>

      <section class="controls-panel">
        <!-- 一级：搜索与筛选入口 -->
        <div class="tier1-controls">
          <div class="search-filter-row">
            <el-input
              v-model="searchKeyword"
              clearable
              :placeholder="searchPlaceholder"
            />
            <el-button
              class="filter-drawer-toggle"
              :class="{ 'is-active': mobileFiltersOpen || advancedFiltersOpen }"
              @click="toggleFiltersPanel"
            >
              筛选{{ activeFilterCount > 0 ? ` (${activeFilterCount})` : '' }}
            </el-button>
          </div>
        </div>

        <!-- 当前筛选摘要 -->
        <div v-if="activeFilterSummary.length > 0" class="active-filter-chips">
          <span
            v-for="chip in activeFilterSummary"
            :key="chip"
            class="filter-summary-chip"
          >
            {{ chip }}
          </span>
          <button type="button" class="chip-reset-btn" @click="resetFilters">清空</button>
        </div>

        <!-- 二级：常用分析（桌面端常驻，手机端随筛选展开） -->
        <div class="tier2-controls" :class="{ 'is-mobile-visible': mobileFiltersOpen }">
          <template v-if="activeDataset === 'top500'">
            <el-segmented v-model="currentMode" :options="modeOptions" block />
            <el-select v-model="selectedTier" placeholder="排名区间" class="full-select">
              <el-option
                v-for="t in tierOptions"
                :key="t.value"
                :label="`排名：${t.label}`"
                :value="t.value"
              />
            </el-select>
          </template>

          <template v-else-if="activeDataset === 'sasac'">
            <el-select
              v-model="selectedIndustry"
              filterable
              clearable
              placeholder="全部行业大类"
              class="full-select"
              @clear="selectedIndustry = 'all'"
            >
              <el-option :label="`全部行业 (${allSasacFeatures.length || 101})`" value="all" />
              <el-option
                v-for="item in industryOptions"
                :key="item.name"
                :label="`${item.name} (${item.count})`"
                :value="item.name"
              />
            </el-select>
          </template>

          <template v-else-if="activeDataset === 'geoinfo'">
            <div class="geoinfo-dist-summary">{{ geoinfoSummaryText }}</div>
            <el-select
              v-model="selectedGeoinfoCategory"
              filterable
              clearable
              placeholder="全部业务大类"
              class="full-select"
              @clear="selectedGeoinfoCategory = 'all'"
            >
              <el-option :label="`全部业务 (${allGeoinfoFeatures.length || 100})`" value="all" />
              <el-option
                v-for="item in geoinfoCategoryOptions"
                :key="item.name"
                :label="`${item.name} (${item.count})`"
                :value="item.name"
              />
            </el-select>
          </template>

          <template v-else>
            <el-segmented v-model="webgisMode" :options="webgisModeOptions" block />
            <div class="webgis-sidebar-actions">
              <el-button class="action-btn" @click="focusZhengzhou">聚焦郑州</el-button>
              <el-button class="action-btn" @click="resetNationalView">返回全国</el-button>
              <el-button class="action-btn" @click="webgisMatrixOpen = true">能力结构</el-button>
            </div>
          </template>
        </div>

        <!-- 三级：高级筛选（默认折叠） -->
        <div
          v-show="advancedFiltersOpen || (mobileSheetOpen && mobileFiltersOpen)"
          class="tier3-controls"
        >
          <template v-if="activeDataset === 'top500'">
            <el-select
              v-model="selectedProvince"
              filterable
              clearable
              placeholder="全部省份"
              class="full-select"
              @clear="selectedProvince = 'all'"
            >
              <el-option label="全部省份 (500)" value="all" />
              <el-option
                v-for="item in provinceOptions"
                :key="item.name"
                :label="`${item.name} (${item.count})`"
                :value="item.name"
              />
            </el-select>
          </template>

          <template v-else-if="activeDataset === 'sasac'">
            <el-select
              v-model="selectedSasacCity"
              filterable
              clearable
              placeholder="全部城市"
              class="full-select"
              @clear="selectedSasacCity = 'all'"
            >
              <el-option :label="`全部城市 (${allSasacFeatures.length || 101})`" value="all" />
              <el-option
                v-for="item in sasacCityOptions"
                :key="item.name"
                :label="`${item.name} (${item.count})`"
                :value="item.name"
              />
            </el-select>
          </template>

          <template v-else-if="activeDataset === 'geoinfo'">
            <el-select v-model="selectedGeoinfoTier" placeholder="排名区间" class="full-select">
              <el-option
                v-for="t in geoinfoTierOptions"
                :key="t.value"
                :label="`排名：${t.label}`"
                :value="t.value"
              />
            </el-select>
            <div class="filter-row-equal">
              <el-select
                v-model="selectedGeoinfoProvince"
                filterable
                clearable
                placeholder="全部省份"
                @clear="selectedGeoinfoProvince = 'all'"
              >
                <el-option :label="`全部省份 (${allGeoinfoFeatures.length || 100})`" value="all" />
                <el-option
                  v-for="item in geoinfoProvinceOptions"
                  :key="item.name"
                  :label="`${item.name} (${item.count})`"
                  :value="item.name"
                />
              </el-select>
              <el-select
                v-model="selectedGeoinfoCity"
                filterable
                clearable
                placeholder="全部城市"
                @clear="selectedGeoinfoCity = 'all'"
              >
                <el-option :label="`全部城市 (${allGeoinfoFeatures.length || 100})`" value="all" />
                <el-option
                  v-for="item in geoinfoCityOptions"
                  :key="item.name"
                  :label="`${item.name} (${item.count})`"
                  :value="item.name"
                />
              </el-select>
            </div>
          </template>

          <template v-else>
            <div class="filter-row-equal">
              <el-select v-model="selectedWebgisRegion" placeholder="地域范围">
                <el-option
                  v-for="r in webgisRegionOptions"
                  :key="r.value"
                  :label="`范围：${r.label}`"
                  :value="r.value"
                />
              </el-select>
              <el-select v-model="selectedWebgisOverlap" placeholder="百强重合">
                <el-option
                  v-for="o in webgisOverlapOptions"
                  :key="o.value"
                  :label="o.label"
                  :value="o.value"
                />
              </el-select>
            </div>
            <el-select
              v-model="selectedWebgisTech"
              filterable
              clearable
              placeholder="全部技术方向 (7类)"
              class="full-select"
              @clear="selectedWebgisTech = 'all'"
            >
              <el-option :label="`全部技术方向 (${allWebgisFeatures.length || 42})`" value="all" />
              <el-option
                v-for="item in webgisTechOptions"
                :key="item.name"
                :label="`${item.name} (${item.count})`"
                :value="item.name"
              />
            </el-select>
            <div class="filter-row-equal">
              <el-select
                v-model="selectedWebgisSource"
                clearable
                placeholder="全部来源"
                @clear="selectedWebgisSource = 'all'"
              >
                <el-option label="全部来源" value="all" />
                <el-option label="2025 地理信息百强" value="geoinfo" />
                <el-option label="2025 最具成长性" value="growth" />
                <el-option label="2026 营收或调研" value="survey2026" />
                <el-option label="WebGIS 专题新增" value="new" />
              </el-select>
              <el-select
                v-model="selectedWebgisCity"
                filterable
                clearable
                placeholder="全部城市"
                @clear="selectedWebgisCity = 'all'"
              >
                <el-option :label="`全部城市 (${allWebgisFeatures.length || 42})`" value="all" />
                <el-option
                  v-for="item in webgisCityOptions"
                  :key="item.name"
                  :label="`${item.name} (${item.count})`"
                  :value="item.name"
                />
              </el-select>
            </div>
          </template>
        </div>
      </section>

      <!-- 简化的双行列表工具栏 -->
      <div class="list-toolbar">
        <div class="list-toolbar-row">
          <span class="list-title">{{ listTitle }}</span>
          <el-segmented
            v-model="listViewMode"
            :options="listViewOptions"
            class="list-mode-segmented"
          />
        </div>
        <div
          v-if="hasActiveFilters || (activeDataset === 'webgis' && listViewMode === 'enterprise')"
          class="list-toolbar-subrow"
        >
          <el-select
            v-if="activeDataset === 'webgis' && listViewMode === 'enterprise'"
            v-model="webgisSortBy"
            size="small"
            class="webgis-sort-select"
          >
            <el-option label="排序：默认名录顺序" value="default" />
            <el-option label="排序：按城市" value="city" />
            <el-option label="排序：按技术方向" value="tech" />
            <el-option label="排序：按地信百强排名" value="geoinfo" />
            <el-option label="排序：郑州关联优先" value="zhengzhou" />
          </el-select>
          <span v-else class="list-scope-hint">{{ datasetScopeNote }}</span>
          <el-button
            v-if="hasActiveFilters"
            link
            type="primary"
            size="small"
            @click="resetFilters"
          >
            重置筛选
          </el-button>
        </div>
      </div>

      <el-scrollbar class="company-list">
        <div v-if="currentLoading" class="list-state">
          <el-skeleton :rows="6" animated />
        </div>
        <div v-else-if="currentLoadError" class="list-state">
          <el-alert
            :title="
              activeDataset === 'sasac'
                ? '中央企业数据加载失败'
                : activeDataset === 'geoinfo'
                  ? '地理信息百强数据加载失败'
                  : activeDataset === 'webgis'
                    ? 'WebGIS 专题数据加载失败'
                    : '企业数据加载失败'
            "
            :description="currentLoadError"
            type="error"
            show-icon
            :closable="false"
          />
          <el-button type="primary" size="small" class="retry-btn" @click="retryCurrentLoad">
            重新加载
          </el-button>
        </div>
        <el-empty
          v-else-if="listViewMode === 'city' && currentCityGroups.length === 0"
          description="未找到匹配城市"
          :image-size="64"
        />
        <el-empty
          v-else-if="listViewMode === 'enterprise' && displayedCompanies.length === 0"
          :description="
            activeDataset === 'sasac'
              ? '未找到匹配的中央企业'
              : activeDataset === 'geoinfo'
                ? '未找到匹配的地理信息百强企业'
                : activeDataset === 'webgis'
                  ? '未找到匹配的 WebGIS 重点企业'
                  : '未找到匹配企业'
          "
          :image-size="64"
        />

        <!-- 城市排行视图 -->
        <template v-else-if="listViewMode === 'city'">
          <button
            v-for="(cityItem, idx) in currentCityGroups"
            :key="cityItem.cityId"
            type="button"
            class="company-item"
            :class="{ 'is-active': selectedCityId === cityItem.cityId }"
            @click="flyToCity(cityItem.cityId)"
          >
            <span class="city-rank-badge">{{ idx + 1 }}</span>
            <div class="company-info">
              <div class="company-name-row">
                <span class="company-name">{{ cityItem.city }}</span>
                <span v-if="activeDataset === 'top500' && cityItem.top10Count > 0" class="city-star-badge">
                  ★ 前10({{ cityItem.top10Count }})
                </span>
                <span v-if="activeDataset === 'webgis' && cityItem.city === '郑州'" class="webgis-branch-note">
                  另有1分支
                </span>
                <span v-else-if="activeDataset === 'webgis' && cityItem.hasDualBranch" class="webgis-branch-note">
                  含郑州分支
                </span>
                <strong class="city-count-pill">{{ cityItem.count }} 家</strong>
              </div>
              <div class="company-meta sasac-meta">
                <span>{{ cityItem.province }}</span>
                <span v-if="activeDataset === 'top500'">总营收 {{ formatRevenue(cityItem.totalRevenue) }}</span>
                <span v-else-if="activeDataset === 'sasac'">{{ cityItem.topIndustry }}</span>
                <span v-else-if="activeDataset === 'geoinfo'">最高 #{{ cityItem.topRank }}</span>
                <span v-else>{{ cityItem.dominantTech }}</span>
              </div>
            </div>
          </button>
        </template>

        <!-- 企业列表视图 -->
        <template v-else-if="activeDataset === 'top500'">
          <button
            v-for="item in displayedCompanies"
            :key="item.enterpriseId"
            type="button"
            class="company-item"
            :class="{ 'is-active': selectedEnterpriseId === item.enterpriseId }"
            @click="flyToEnterprise(item.enterpriseId)"
          >
            <el-tag
              :type="rankTagType(item.rank)"
              effect="dark"
              size="small"
              class="rank-tag"
            >
              {{ item.rank }}
            </el-tag>
            <div class="company-info">
              <div class="company-name" :title="item.name">{{ item.name }}</div>
              <div class="company-meta">
                <span>{{ item.city }}</span>
                <span>{{ formatRevenue(item.revenue) }}</span>
              </div>
            </div>
          </button>
        </template>

        <template v-else-if="activeDataset === 'sasac'">
          <button
            v-for="item in displayedCompanies"
            :key="item.enterpriseId"
            type="button"
            class="company-item"
            :class="{ 'is-active': selectedEnterpriseId === item.enterpriseId }"
            @click="flyToEnterprise(item.enterpriseId)"
          >
            <span class="sasac-index-tag" :title="`名录序号 ${item.sourceIndex}`">
              {{ item.sourceIndex }}
            </span>
            <div class="company-info">
              <div class="company-name-row">
                <span class="company-name" :title="item.name">{{ item.name }}</span>
                <el-tag
                  v-if="item.remark"
                  size="small"
                  type="warning"
                  effect="light"
                  class="pending-city-tag"
                  :title="item.remark"
                >
                  待确认
                </el-tag>
              </div>
              <div class="company-meta sasac-meta">
                <span>{{ item.city }} · {{ item.industry }}</span>
                <span class="sasac-subsector" :title="item.subsector">{{ item.subsector }}</span>
              </div>
            </div>
          </button>
        </template>

        <template v-else-if="activeDataset === 'geoinfo'">
          <button
            v-for="item in displayedCompanies"
            :key="item.enterpriseId"
            type="button"
            class="company-item"
            :class="{ 'is-active': selectedEnterpriseId === item.enterpriseId }"
            @click="flyToEnterprise(item.enterpriseId)"
          >
            <span class="geoinfo-rank-tag" :title="`百强排名 #${item.rank}`">
              {{ item.rank }}
            </span>
            <div class="company-info">
              <div class="company-name" :title="item.name">{{ item.name }}</div>
              <div class="company-meta sasac-meta">
                <span>{{ item.city }} · {{ item.category }}</span>
                <span class="sasac-subsector" :title="item.rawTrack">{{ item.rawTrack }}</span>
              </div>
            </div>
          </button>
        </template>

        <template v-else>
          <button
            v-for="item in displayedCompanies"
            :key="item.enterpriseId"
            type="button"
            class="company-item"
            :class="{ 'is-active': selectedEnterpriseId === item.enterpriseId }"
            @click="flyToEnterprise(item.enterpriseId)"
          >
            <span class="webgis-index-tag" :title="`名录序号 ${item.sourceIndex}`">
              {{ item.sourceIndex }}
            </span>
            <div class="company-info">
              <div class="company-name-row">
                <span class="company-name" :title="item.name">{{ item.name }}</span>
                <span
                  class="webgis-role-badge"
                  :class="item.isZhengzhouRelated ? 'is-zz' : 'is-nat'"
                >
                  {{ item.isDualCity ? '郑州分支' : item.regionRole === '郑州重点机构' ? '郑州机构' : item.regionRole === '郑州本地企业' ? '郑州本地' : '全国重点' }}
                </span>
              </div>
              <div class="company-meta sasac-meta">
                <span>{{ item.rawCity }} · {{ item.techCategory }}</span>
              </div>
              <div class="webgis-evidence-row">
                <span v-if="item.geoinfoRank" class="webgis-ev-chip is-overlap">
                  亦为 2025 地信百强第 {{ item.geoinfoRank }} 名
                </span>
                <span v-else class="webgis-ev-chip is-new">WebGIS 专题新增</span>
                <span v-if="item.hasGrowth" class="webgis-ev-chip is-growth">成长性</span>
              </div>
            </div>
          </button>
        </template>
      </el-scrollbar>

      <div
        v-if="!currentLoading && !currentLoadError && listViewMode === 'enterprise' && filteredCount > pageSize"
        class="list-pagination"
      >
        <el-pagination
          v-model:current-page="currentPage"
          :page-size="pageSize"
          :total="filteredCount"
          size="small"
          layout="prev, pager, next"
          :pager-count="5"
          background
        />
      </div>
    </aside>

    <main class="map-container">
      <div ref="mapRef" class="map" tabindex="0"></div>

      <!-- PC 端侧栏折叠/展开按钮 (统一 32px 规范) -->
      <el-button
        class="sidebar-toggle-btn"
        :title="sidebarCollapsed ? '展开榜单' : '收起榜单'"
        :aria-label="sidebarCollapsed ? '展开榜单' : '收起榜单'"
        @click="toggleSidebar"
      >
        {{ sidebarCollapsed ? '›' : '‹' }}
      </el-button>

      <!-- 手机端底部悬浮唤起榜单按钮（仅此处保留胶囊形状） -->
      <el-button
        type="primary"
        round
        class="mobile-drawer-btn"
        @click="mobileSheetOpen = true"
      >
        打开榜单 · {{ filteredCount }}
      </el-button>

      <div v-if="currentLoading" class="map-status-overlay">
        <span class="map-status-spinner"></span>
        <span>
          {{
            activeDataset === 'sasac'
              ? '正在加载中央企业数据...'
              : activeDataset === 'geoinfo'
                ? '正在加载地理信息百强数据...'
                : activeDataset === 'webgis'
                  ? '正在加载 WebGIS 专题数据...'
                  : '正在加载企业地理数据...'
          }}
        </span>
      </div>
      <div v-else-if="currentLoadError" class="map-status-overlay is-error">
        <span>
          {{
            activeDataset === 'sasac'
              ? '中央企业数据加载失败'
              : activeDataset === 'geoinfo'
                ? '地理信息百强数据加载失败'
                : activeDataset === 'webgis'
                  ? 'WebGIS 专题数据加载失败'
                  : '地理数据加载失败'
          }}
        </span>
        <el-button type="primary" size="small" @click="retryCurrentLoad">重新加载</el-button>
      </div>

      <!-- 统一城市悬浮提示 -->
      <div v-if="hoverTip" class="geoinfo-hover-tip">
        <strong>{{ hoverTip.city }}</strong>
        <span>{{ hoverTip.primary }}</span>
        <span v-if="hoverTip.secondary" class="geoinfo-hover-top">{{ hoverTip.secondary }}</span>
      </div>

      <!-- 手机端右上角“地图工具”合并入口（WebGIS 专题下使用） -->
      <div v-if="activeDataset === 'webgis'" class="mobile-map-tools">
        <el-dropdown trigger="click" @command="handleMobileMapTool">
          <el-button class="map-tool-btn">地图工具 ▾</el-button>
          <template #dropdown>
            <el-dropdown-menu>
              <el-dropdown-item command="zz">聚焦郑州</el-dropdown-item>
              <el-dropdown-item command="all">返回全国</el-dropdown-item>
              <el-dropdown-item command="matrix">能力结构图谱</el-dropdown-item>
            </el-dropdown-menu>
          </template>
        </el-dropdown>
      </div>

      <!-- 右上角唯一底图切换控件（32px 统一规格） -->
      <div class="basemap-floating">
        <el-segmented v-model="currentBasemap" :options="basemapOptions" />
      </div>

      <!-- 手机端图例弹出按钮 -->
      <el-button
        class="mobile-legend-btn"
        @click="mobileLegendOpen = !mobileLegendOpen"
      >
        图例
      </el-button>

      <!-- 可折叠精简图例（200-220px） -->
      <div
        class="legend-card"
        :class="{ 'is-mobile-open': mobileLegendOpen }"
      >
        <button
          type="button"
          class="legend-header-btn"
          @click="legendCollapsed = !legendCollapsed"
        >
          <span>图例</span>
          <span class="legend-chevron">{{ legendCollapsed ? '▸' : '▾' }}</span>
        </button>

        <div v-show="!legendCollapsed" class="legend-body">
          <template v-if="activeDataset === 'top500'">
            <div class="legend-row">
              <span class="dot" style="background:#2563eb"></span>
              <span>{{ currentMode === 'revenue' ? '大小=企业数 · 色=营收' : '气泡大小=企业数量' }}</span>
            </div>
            <div class="legend-row">
              <span class="legend-num-badge">70</span>
              <span>气泡数字=城市企业数</span>
            </div>
            <template v-if="currentMode === 'revenue'">
              <div class="legend-subtitle">城市/省域总营收</div>
              <div class="legend-choropleth">
                <span class="choropleth-item"><i style="background:#e0e7ff"></i>&lt;1万亿</span>
                <span class="choropleth-item"><i style="background:#818cf8"></i>3–10</span>
                <span class="choropleth-item"><i style="background:#312e81"></i>25+</span>
              </div>
            </template>
            <template v-else-if="currentMode === 'province'">
              <div class="legend-subtitle">省域底色（企业数）</div>
              <div class="legend-choropleth">
                <span class="choropleth-item"><i style="background:#dbeafe"></i>1–3</span>
                <span class="choropleth-item"><i style="background:#60a5fa"></i>11–25</span>
                <span class="choropleth-item"><i style="background:#1e3a8a"></i>51+</span>
              </div>
            </template>
          </template>

          <template v-else-if="activeDataset === 'sasac'">
            <div class="legend-row"><span class="dot" style="background:#ea580c"></span> 气泡大小=城市央企数</div>
            <div class="legend-row"><span class="legend-num-badge">70</span> 城市按中心点聚合</div>
          </template>

          <template v-else-if="activeDataset === 'geoinfo'">
            <div class="legend-row"><span class="dot" style="background:#0d9488"></span> 气泡大小=百强企业数</div>
            <div class="legend-subtitle">省域底色（企业数）</div>
            <div class="legend-choropleth">
              <span class="choropleth-item"><i style="background:#ccfbf1"></i>1</span>
              <span class="choropleth-item"><i style="background:#5eead4"></i>4–6</span>
              <span class="choropleth-item"><i style="background:#0f766e"></i>13+</span>
            </div>
          </template>

          <template v-else>
            <template v-if="webgisMode === 'region'">
              <div class="legend-row"><span class="dot" style="background:#ea580c"></span> 郑州本地企业/机构</div>
              <div class="legend-row"><span class="dot" style="background:#0284c7"></span> 全国重点企业</div>
              <div class="legend-row"><span class="dot-ring"></span> 含郑州分支城市</div>
            </template>
            <div v-else class="legend-tech-grid">
              <div v-for="cat in webgisTechColorList" :key="cat.name" class="legend-row">
                <span class="dot" :style="{ background: cat.color }"></span>
                <span class="legend-tech-name">{{ cat.short }}</span>
              </div>
            </div>
          </template>
        </div>
      </div>
    </main>

    <!-- 统一城市汇总弹窗 -->
    <div ref="popupRef" class="ol-popup is-sasac-popup">
      <el-button
        class="ol-popup-closer"
        text
        circle
        size="small"
        aria-label="关闭"
        @click="closePopup"
      >
        ×
      </el-button>

      <div v-if="popupData?.type === 'top500-city'">
        <div class="popup-title">{{ popupData.city }} · {{ popupData.items.length }} 家 2026 中国企业 500 强</div>
        <div class="sasac-popup-meta">
          <el-tag size="small" type="primary" effect="plain">定位粒度：城市中心</el-tag>
          <span class="sasac-popup-province">{{ popupData.province }}</span>
          <span class="top500-popup-rev">总营收 {{ formatRevenue(popupData.totalRevenue) }}</span>
          <span v-if="popupData.top50Count > 0" class="top500-top50-badge">前50名 {{ popupData.top50Count }} 家</span>
        </div>
        <el-scrollbar ref="cityPopupScrollRef" max-height="200px">
          <div class="popup-cluster-list">
            <button
              v-for="c in popupData.items"
              :key="c.enterpriseId"
              :data-enterprise-id="c.enterpriseId"
              type="button"
              class="popup-top500-item"
              :class="{ 'is-active': selectedEnterpriseId === c.enterpriseId }"
              @click="selectPopupItem(c.enterpriseId)"
            >
              <div class="popup-sasac-item-top">
                <span class="popup-top500-rank">#{{ c.rank }}</span>
                <span class="popup-sasac-name">{{ c.name }}</span>
              </div>
              <div class="popup-sasac-item-sub">
                <span>营业收入</span>
                <span>{{ formatRevenue(c.revenue) }}</span>
              </div>
            </button>
          </div>
        </el-scrollbar>
      </div>

      <div v-else-if="popupData?.type === 'sasac-city'">
        <div class="popup-title">{{ popupData.city }} · {{ popupData.items.length }} 家中央企业</div>
        <div class="sasac-popup-meta">
          <el-tag size="small" type="warning" effect="plain">定位粒度：城市中心</el-tag>
          <span class="sasac-popup-province">{{ popupData.province }}</span>
        </div>
        <div class="sasac-popup-summary">
          <span
            v-for="ind in popupData.industrySummary"
            :key="ind.name"
            class="sasac-summary-chip"
          >
            {{ ind.name }} {{ ind.count }}
          </span>
        </div>
        <el-scrollbar ref="cityPopupScrollRef" max-height="200px">
          <div class="popup-cluster-list">
            <button
              v-for="c in popupData.items"
              :key="c.enterpriseId"
              :data-enterprise-id="c.enterpriseId"
              type="button"
              class="popup-sasac-item"
              :class="{ 'is-active': selectedEnterpriseId === c.enterpriseId }"
              @click="selectPopupItem(c.enterpriseId)"
            >
              <div class="popup-sasac-item-top">
                <span class="popup-sasac-index">#{{ c.sourceIndex }}</span>
                <span class="popup-sasac-name">{{ c.name }}</span>
              </div>
              <div class="popup-sasac-item-sub">
                <span>{{ c.industry }}</span>
                <span>{{ c.subsector }}</span>
              </div>
              <div v-if="c.remark" class="popup-sasac-remark">
                <el-tag size="small" type="warning" effect="light">总部城市待确认</el-tag>
                <span>{{ c.remark }}</span>
              </div>
            </button>
          </div>
        </el-scrollbar>
      </div>

      <div v-else-if="popupData?.type === 'geoinfo-city'">
        <div class="popup-title">{{ popupData.city }} · {{ popupData.items.length }} 家百强企业</div>
        <div class="sasac-popup-meta">
          <el-tag size="small" type="success" effect="plain">定位粒度：城市中心</el-tag>
          <span class="sasac-popup-province">{{ popupData.province }}</span>
          <span class="geoinfo-top10-badge">前 10 名 {{ popupData.top10Count }} 家</span>
        </div>
        <div class="sasac-popup-summary">
          <span
            v-for="cat in popupData.categorySummary"
            :key="cat.name"
            class="geoinfo-summary-chip"
          >
            {{ cat.name }} {{ cat.count }}
          </span>
        </div>
        <el-scrollbar ref="cityPopupScrollRef" max-height="200px">
          <div class="popup-cluster-list">
            <button
              v-for="c in popupData.items"
              :key="c.enterpriseId"
              :data-enterprise-id="c.enterpriseId"
              type="button"
              class="popup-geoinfo-item"
              :class="{ 'is-active': selectedEnterpriseId === c.enterpriseId }"
              @click="selectPopupItem(c.enterpriseId)"
            >
              <div class="popup-sasac-item-top">
                <span class="popup-geoinfo-rank">#{{ c.rank }}</span>
                <span class="popup-sasac-name">{{ c.name }}</span>
              </div>
              <div class="popup-sasac-item-sub">
                <span>{{ c.rawTrack }}</span>
                <span class="popup-geoinfo-cat">{{ c.category }}</span>
              </div>
            </button>
          </div>
        </el-scrollbar>
      </div>

      <div v-else-if="popupData?.type === 'webgis-city'">
        <div class="popup-title">
          {{ popupData.city }} · {{ popupData.items.length }} 家{{ popupData.city === '郑州' ? '本地重点企业' : '重点企业' }}
        </div>
        <div class="sasac-popup-meta">
          <el-tag size="small" type="info" effect="plain">定位粒度：城市中心</el-tag>
          <span class="sasac-popup-province">{{ popupData.province }}</span>
          <span v-if="popupData.city === '郑州' && popupData.branchItems.length > 0" class="webgis-branch-banner">
            另有 {{ popupData.branchItems.length }} 家全国企业设有郑州分支
          </span>
        </div>
        <div class="sasac-popup-summary">
          <span
            v-for="t in popupData.techSummary"
            :key="t.name"
            class="webgis-summary-chip"
          >
            {{ t.short }} {{ t.count }}
          </span>
        </div>
        <el-scrollbar ref="cityPopupScrollRef" max-height="200px">
          <div class="popup-cluster-list">
            <template v-if="popupData.city === '郑州'">
              <div v-if="popupData.zzEnterpriseItems.length > 0" class="popup-group-label">郑州本地上榜企业</div>
              <button
                v-for="c in popupData.zzEnterpriseItems"
                :key="c.enterpriseId"
                :data-enterprise-id="c.enterpriseId"
                type="button"
                class="popup-webgis-item"
                :class="{ 'is-active': selectedEnterpriseId === c.enterpriseId }"
                @click="selectPopupItem(c.enterpriseId)"
              >
                <div class="popup-sasac-item-top">
                  <span class="popup-webgis-index">#{{ c.sourceIndex }}</span>
                  <span class="popup-sasac-name">{{ c.name }}</span>
                </div>
                <div class="popup-sasac-item-sub">
                  <span>{{ c.techCategory }}</span>
                  <span v-if="c.geoinfoRank" class="webgis-popup-overlap">亦为 2025 地信百强第 {{ c.geoinfoRank }} 名</span>
                </div>
              </button>

              <div v-if="popupData.zzOrgItems.length > 0" class="popup-group-label">郑州水利与数字孪生机构/企业</div>
              <button
                v-for="c in popupData.zzOrgItems"
                :key="c.enterpriseId"
                :data-enterprise-id="c.enterpriseId"
                type="button"
                class="popup-webgis-item"
                :class="{ 'is-active': selectedEnterpriseId === c.enterpriseId }"
                @click="selectPopupItem(c.enterpriseId)"
              >
                <div class="popup-sasac-item-top">
                  <span class="popup-webgis-index">#{{ c.sourceIndex }}</span>
                  <span class="popup-sasac-name">{{ c.name }}</span>
                </div>
                <div class="popup-sasac-item-sub">
                  <span>{{ c.techCategory }}</span>
                  <span>{{ c.regionRole }}</span>
                </div>
              </button>

              <div v-if="popupData.branchItems.length > 0" class="popup-group-label">外地龙头郑州分支</div>
              <button
                v-for="c in popupData.branchItems"
                :key="c.enterpriseId"
                :data-enterprise-id="c.enterpriseId"
                type="button"
                class="popup-webgis-item is-branch-item"
                :class="{ 'is-active': selectedEnterpriseId === c.enterpriseId }"
                @click="selectPopupItem(c.enterpriseId)"
              >
                <div class="popup-sasac-item-top">
                  <span class="popup-webgis-index">#{{ c.sourceIndex }}</span>
                  <span class="popup-sasac-name">{{ c.name }}</span>
                </div>
                <div class="popup-sasac-item-sub">
                  <span>{{ c.techCategory }}</span>
                  <span v-if="c.geoinfoRank" class="webgis-popup-overlap">亦为 2025 地信百强第 {{ c.geoinfoRank }} 名</span>
                </div>
              </button>
            </template>

            <template v-else>
              <button
                v-for="c in popupData.items"
                :key="c.enterpriseId"
                :data-enterprise-id="c.enterpriseId"
                type="button"
                class="popup-webgis-item"
                :class="{ 'is-active': selectedEnterpriseId === c.enterpriseId }"
                @click="selectPopupItem(c.enterpriseId)"
              >
                <div class="popup-sasac-item-top">
                  <span class="popup-webgis-index">#{{ c.sourceIndex }}</span>
                  <span class="popup-sasac-name">{{ c.name }}</span>
                  <el-tag v-if="c.isDualCity" size="small" type="warning" effect="light">郑州研发/分公司</el-tag>
                </div>
                <div class="popup-sasac-item-sub">
                  <span>{{ c.techCategory }}</span>
                  <span v-if="c.geoinfoRank" class="webgis-popup-overlap">亦为 2025 地信百强第 {{ c.geoinfoRank }} 名</span>
                </div>
                <div class="popup-webgis-dir">{{ c.businessDirection }}</div>
              </button>
            </template>
          </div>
        </el-scrollbar>
      </div>
    </div>

    <!-- WebGIS 能力结构辅助图弹窗 -->
    <el-dialog
      v-model="webgisMatrixOpen"
      title="2025—2026 WebGIS 重点企业 · 能力结构分析"
      width="860px"
      class="webgis-matrix-dialog"
    >
      <div class="matrix-section">
        <h4>7 大技术方向分布（共 {{ filteredCount }} 家匹配）</h4>
        <div class="tech-bars">
          <div v-for="t in webgisTechStats" :key="t.name" class="tech-bar-row">
            <span class="tech-bar-label">{{ t.name }}</span>
            <div class="tech-bar-track">
              <div
                class="tech-bar-fill"
                :style="{ width: `${t.pct}%`, background: t.color }"
              ></div>
            </div>
            <span class="tech-bar-val">{{ t.count }} 家 ({{ t.pct }}%)</span>
          </div>
        </div>
      </div>

      <div class="matrix-section">
        <h4>城市 × 技术方向矩阵</h4>
        <div class="matrix-table-wrap">
          <table class="matrix-table">
            <thead>
              <tr>
                <th>城市</th>
                <th>合计</th>
                <th v-for="col in webgisTechColorList" :key="col.name" :title="col.name">
                  {{ col.short }}
                </th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="row in webgisMatrixRows" :key="row.city">
                <td class="matrix-city-cell">{{ row.city }}</td>
                <td><strong>{{ row.total }}</strong></td>
                <td
                  v-for="col in webgisTechColorList"
                  :key="col.name"
                  :class="{ 'has-val': row.counts[col.name] > 0 }"
                >
                  {{ row.counts[col.name] || '·' }}
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </el-dialog>
  </div>
</template>

<script setup>
import { nextTick } from 'vue';
import Feature from 'ol/Feature.js';
import Point from 'ol/geom/Point.js';
import OlMap from 'ol/Map.js';
import View from 'ol/View.js';
import Overlay from 'ol/Overlay.js';
import TileLayer from 'ol/layer/Tile.js';
import VectorLayer from 'ol/layer/Vector.js';
import XYZ from 'ol/source/XYZ.js';
import VectorSource from 'ol/source/Vector.js';
import GeoJSON from 'ol/format/GeoJSON.js';
import TopoJSON from 'ol/format/TopoJSON.js';
import { useGeographic } from 'ol/proj.js';
import { defaults as defaultControls, FullScreen, MousePosition, ScaleLine } from 'ol/control.js';
import { defaults as defaultInteractions } from 'ol/interaction/defaults.js';
import { createStringXY } from 'ol/coordinate.js';
import Style from 'ol/style/Style.js';
import CircleStyle from 'ol/style/Circle.js';
import Fill from 'ol/style/Fill.js';
import Stroke from 'ol/style/Stroke.js';
import Text from 'ol/style/Text.js';

useGeographic();

const TDT_KEY = import.meta.env.VITE_TDT_KEY || '';
const formatGeoJSON = new GeoJSON();

const MAJOR_CITIES = new Set([
  '北京', '上海', '深圳', '广州', '杭州', '武汉', '成都', '南京', '重庆', '郑州',
]);

const appShellRef = ref(null);
const mapRef = ref(null);
const popupRef = ref(null);
const cityPopupScrollRef = ref(null);

const activeDataset = ref('top500');
const currentBasemap = ref('tdt-vec');
const currentMode = ref('count');
const listViewMode = ref('city');

const advancedFiltersOpen = ref(false);
const mobileFiltersOpen = ref(false);
const legendCollapsed = ref(false);
const mobileLegendOpen = ref(false);

const selectedTier = ref('all');
const selectedProvince = ref('all');
const selectedIndustry = ref('all');
const selectedSasacCity = ref('all');
const selectedGeoinfoTier = ref('all');
const selectedGeoinfoCategory = ref('all');
const selectedGeoinfoProvince = ref('all');
const selectedGeoinfoCity = ref('all');
const webgisMode = ref('region');
const selectedWebgisRegion = ref('all');
const selectedWebgisOverlap = ref('all');
const selectedWebgisTech = ref('all');
const selectedWebgisSource = ref('all');
const selectedWebgisCity = ref('all');
const webgisSortBy = ref('default');
const webgisMatrixOpen = ref(false);
const searchKeyword = ref('');

const datasetTabOptions = [
  { label: '500 强', value: 'top500' },
  { label: '央企 101', value: 'sasac' },
  { label: '地信百强', value: 'geoinfo' },
  { label: 'WebGIS', value: 'webgis' },
];

const basemapOptions = [
  { label: '矢量', value: 'tdt-vec' },
  { label: '影像', value: 'tdt-img' },
];

const modeOptions = [
  { label: '企业数量', value: 'count' },
  { label: '营收规模', value: 'revenue' },
  { label: '省域分布', value: 'province' },
];

const webgisModeOptions = [
  { label: '地域分布', value: 'region' },
  { label: '技术方向', value: 'tech' },
];

const webgisRegionOptions = [
  { label: '全部', value: 'all' },
  { label: '郑州关联', value: 'zhengzhou' },
  { label: '纯全国', value: 'national' },
];

const webgisOverlapOptions = [
  { label: '全部 42', value: 'all' },
  { label: '百强重合', value: 'overlap' },
  { label: '专题新增', value: 'new' },
];

const webgisTechColorList = [
  { name: 'GIS 基础平台与 WebGIS 引擎', short: 'GIS平台', color: '#2563eb' },
  { name: '三维 GIS、实景三维、CIM 与数字孪生', short: '三维CIM', color: '#7c3aed' },
  { name: '遥感、空天信息与时空大数据', short: '遥感空天', color: '#0891b2' },
  { name: '地图、导航与位置智能', short: '地图导航', color: '#db2777' },
  { name: '自然资源、政务与不动产 GIS', short: '自然资源', color: '#059669' },
  { name: '水利、能源、城市安全等行业 GIS', short: '水利行业', color: '#ea580c' },
  { name: '测绘勘察与规划设计', short: '测绘规划', color: '#65a30d' },
];

const webgisTechColorMap = Object.fromEntries(webgisTechColorList.map((t) => [t.name, t.color]));
const webgisTechShortMap = Object.fromEntries(webgisTechColorList.map((t) => [t.name, t.short]));

const listViewOptions = [
  { label: '城市排行', value: 'city' },
  { label: '企业列表', value: 'enterprise' },
];

const tierOptions = [
  { label: '全部', value: 'all', min: 1, max: 500 },
  { label: '前50', value: 'top50', min: 1, max: 50 },
  { label: '前100', value: 'top100', min: 1, max: 100 },
  { label: '101–300', value: 'mid', min: 101, max: 300 },
  { label: '301–500', value: 'tail', min: 301, max: 500 },
];

const geoinfoTierOptions = [
  { label: '全部', value: 'all', min: 1, max: 100 },
  { label: '1–10', value: 't10', min: 1, max: 10 },
  { label: '11–30', value: 't30', min: 11, max: 30 },
  { label: '31–60', value: 't60', min: 31, max: 60 },
  { label: '61–100', value: 't100', min: 61, max: 100 },
];

const allTop500Features = shallowRef([]);
const filteredTop500Features = shallowRef([]);
const top500CityGroups = shallowRef([]);
const provinceOptions = ref([]);

const allSasacFeatures = shallowRef([]);
const filteredSasacFeatures = shallowRef([]);
const sasacCityGroups = shallowRef([]);
const industryOptions = ref([]);
const sasacCityOptions = ref([]);
const sasacLoaded = ref(false);

const allGeoinfoFeatures = shallowRef([]);
const filteredGeoinfoFeatures = shallowRef([]);
const geoinfoCityGroups = shallowRef([]);
const geoinfoCategoryOptions = ref([]);
const geoinfoProvinceOptions = ref([]);
const geoinfoCityOptions = ref([]);
const geoinfoLoaded = ref(false);

const allWebgisFeatures = shallowRef([]);
const filteredWebgisFeatures = shallowRef([]);
const webgisCityGroups = shallowRef([]);
const webgisTechOptions = ref([]);
const webgisCityOptions = ref([]);
const webgisLoaded = ref(false);

const popupData = ref(null);
const hoverTip = ref(null);
const selectedEnterpriseId = ref(null);
const selectedCityId = ref(null);
let hoveredCityId = null;

const top500Loading = ref(true);
const top500LoadError = ref('');
const sasacLoading = ref(false);
const sasacLoadError = ref('');
const geoinfoLoading = ref(false);
const geoinfoLoadError = ref('');
const webgisLoading = ref(false);
const webgisLoadError = ref('');

const currentPage = ref(1);
const pageSize = 50;
const sidebarCollapsed = ref(false);
const mobileSheetOpen = ref(false);

const headerSubtitle = computed(() => {
  if (activeDataset.value === 'sasac') return '当前视角：国务院国资委中央企业 101 家';
  if (activeDataset.value === 'geoinfo') return '当前视角：2025 地理信息产业百强企业';
  if (activeDataset.value === 'webgis') return '当前视角：2025—2026 WebGIS 重点企业观察';
  return '当前视角：2026 中国企业 500 强';
});

const datasetScopeNote = computed(() => {
  if (activeDataset.value === 'sasac') return '国资委名录 · 城市中心定位';
  if (activeDataset.value === 'geoinfo') return '2025百强名录 · 城市中心定位';
  if (activeDataset.value === 'webgis') return '重点样本观察 · 非普查';
  return '2026榜单 · 城市中心定位';
});

const searchPlaceholder = computed(() => {
  if (activeDataset.value === 'sasac') return '搜索央企、城市或行业...';
  if (activeDataset.value === 'geoinfo') return '搜索百强企业、城市或赛道...';
  if (activeDataset.value === 'webgis') return '搜索企业名称或技术关键词...';
  return '搜索企业、城市或排名...';
});

watch(
  activeDataset,
  (val) => {
    if (val === 'sasac') {
      document.title = '中国重点企业空间分布 · 央企101';
    } else if (val === 'geoinfo') {
      document.title = '中国重点企业空间分布 · 地信百强';
    } else if (val === 'webgis') {
      document.title = '中国重点企业空间分布 · WebGIS专题';
    } else {
      document.title = '中国重点企业空间分布 · 500强';
    }
  },
  { immediate: true }
);

const currentLoading = computed(() => {
  if (activeDataset.value === 'sasac') return sasacLoading.value;
  if (activeDataset.value === 'geoinfo') return geoinfoLoading.value;
  if (activeDataset.value === 'webgis') return webgisLoading.value;
  return top500Loading.value;
});

const currentLoadError = computed(() => {
  if (activeDataset.value === 'sasac') return sasacLoadError.value;
  if (activeDataset.value === 'geoinfo') return geoinfoLoadError.value;
  if (activeDataset.value === 'webgis') return webgisLoadError.value;
  return top500LoadError.value;
});

const activeFilterSummary = computed(() => {
  const chips = [];
  if (searchKeyword.value.trim()) chips.push(`关键词: ${searchKeyword.value.trim()}`);
  if (activeDataset.value === 'top500') {
    if (selectedTier.value !== 'all') {
      const t = tierOptions.find((x) => x.value === selectedTier.value);
      if (t) chips.push(`排名 ${t.label}`);
    }
    if (selectedProvince.value && selectedProvince.value !== 'all') chips.push(selectedProvince.value);
  } else if (activeDataset.value === 'sasac') {
    if (selectedIndustry.value && selectedIndustry.value !== 'all') chips.push(selectedIndustry.value);
    if (selectedSasacCity.value && selectedSasacCity.value !== 'all') chips.push(selectedSasacCity.value);
  } else if (activeDataset.value === 'geoinfo') {
    if (selectedGeoinfoTier.value !== 'all') {
      const t = geoinfoTierOptions.find((x) => x.value === selectedGeoinfoTier.value);
      if (t) chips.push(`排名 ${t.label}`);
    }
    if (selectedGeoinfoCategory.value && selectedGeoinfoCategory.value !== 'all') chips.push(selectedGeoinfoCategory.value);
    if (selectedGeoinfoProvince.value && selectedGeoinfoProvince.value !== 'all') chips.push(selectedGeoinfoProvince.value);
    if (selectedGeoinfoCity.value && selectedGeoinfoCity.value !== 'all') chips.push(selectedGeoinfoCity.value);
  } else {
    if (selectedWebgisRegion.value !== 'all') {
      chips.push(selectedWebgisRegion.value === 'zhengzhou' ? '郑州关联' : '纯全国');
    }
    if (selectedWebgisOverlap.value !== 'all') {
      chips.push(selectedWebgisOverlap.value === 'overlap' ? '百强重合' : '专题新增');
    }
    if (selectedWebgisTech.value && selectedWebgisTech.value !== 'all') {
      chips.push(webgisTechShortMap[selectedWebgisTech.value] || selectedWebgisTech.value);
    }
    if (selectedWebgisSource.value && selectedWebgisSource.value !== 'all') chips.push(`来源:${selectedWebgisSource.value}`);
    if (selectedWebgisCity.value && selectedWebgisCity.value !== 'all') chips.push(selectedWebgisCity.value);
  }
  return chips;
});

const activeFilterCount = computed(() => activeFilterSummary.value.length);
const hasActiveFilters = computed(() => activeFilterCount.value > 0);

function toggleFiltersPanel() {
  if (window.innerWidth <= 800) {
    mobileFiltersOpen.value = !mobileFiltersOpen.value;
  } else {
    advancedFiltersOpen.value = !advancedFiltersOpen.value;
  }
}

function handleMobileMapTool(cmd) {
  if (cmd === 'zz') focusZhengzhou();
  else if (cmd === 'all') resetNationalView();
  else if (cmd === 'matrix') webgisMatrixOpen.value = true;
}

const totalRevenueTrillion = computed(() => {
  const sum = allTop500Features.value.reduce((acc, f) => acc + (f.get('revenue') || 0), 0);
  return sum ? (sum / 100000000).toFixed(2) : '--';
});

const top500CityCount = computed(() => {
  const set = new Set(allTop500Features.value.map((f) => f.get('city')).filter((c) => c && c !== '未知'));
  return set.size || '--';
});

const sasacCityCount = computed(() => {
  const set = new Set(allSasacFeatures.value.map((f) => f.get('city')).filter(Boolean));
  return set.size || '--';
});

const sasacIndustryCount = computed(() => {
  const set = new Set(allSasacFeatures.value.map((f) => f.get('industry')).filter(Boolean));
  return set.size || '--';
});

const geoinfoCityCount = computed(() => {
  const set = new Set(allGeoinfoFeatures.value.map((f) => f.get('city')).filter(Boolean));
  return set.size || '--';
});

const geoinfoProvinceCount = computed(() => {
  const set = new Set(allGeoinfoFeatures.value.map((f) => f.get('province')).filter(Boolean));
  return set.size || '--';
});

const webgisCityFieldCount = computed(() => {
  const set = new Set(allWebgisFeatures.value.map((f) => f.get('rawCity')).filter(Boolean));
  return set.size || '--';
});

const webgisZhengzhouCount = computed(() => {
  return allWebgisFeatures.value.filter((f) => f.get('isZhengzhouRelated')).length || '--';
});

const webgisTechStats = computed(() => {
  const total = filteredWebgisFeatures.value.length || 1;
  const counts = {};
  for (const f of filteredWebgisFeatures.value) {
    const t = f.get('techCategory');
    counts[t] = (counts[t] || 0) + 1;
  }
  return webgisTechColorList
    .map((item) => ({
      ...item,
      count: counts[item.name] || 0,
      pct: Math.round(((counts[item.name] || 0) / total) * 100),
    }))
    .sort((a, b) => b.count - a.count);
});

const webgisMatrixRows = computed(() => {
  const rowsMap = new Map();
  for (const f of filteredWebgisFeatures.value) {
    const city = f.get('city');
    const tech = f.get('techCategory');
    if (!rowsMap.has(city)) {
      rowsMap.set(city, { city, total: 0, counts: {} });
    }
    const row = rowsMap.get(city);
    row.total++;
    row.counts[tech] = (row.counts[tech] || 0) + 1;
  }
  return [...rowsMap.values()].sort((a, b) => b.total - a.total);
});

const geoinfoSummaryText = computed(() => {
  if (!allGeoinfoFeatures.value.length) return '北京 29 家 · 前 4 城市占 50%';
  const cityCounts = new Map();
  for (const f of allGeoinfoFeatures.value) {
    const c = f.get('city');
    cityCounts.set(c, (cityCounts.get(c) || 0) + 1);
  }
  const sorted = [...cityCounts.entries()].sort((a, b) => b[1] - a[1]);
  const topCity = sorted[0];
  const top4Sum = sorted.slice(0, 4).reduce((acc, [, n]) => acc + n, 0);
  const pct = Math.round((top4Sum / allGeoinfoFeatures.value.length) * 100);
  return `${topCity[0]} ${topCity[1]} 家 · 前 4 城市占 ${pct}%`;
});

const filteredCount = computed(() => {
  if (activeDataset.value === 'sasac') return filteredSasacFeatures.value.length;
  if (activeDataset.value === 'geoinfo') return filteredGeoinfoFeatures.value.length;
  if (activeDataset.value === 'webgis') return filteredWebgisFeatures.value.length;
  return filteredTop500Features.value.length;
});

const currentCityGroups = computed(() => {
  if (activeDataset.value === 'sasac') return sasacCityGroups.value;
  if (activeDataset.value === 'geoinfo') return geoinfoCityGroups.value;
  if (activeDataset.value === 'webgis') return webgisCityGroups.value;
  return top500CityGroups.value;
});

const listTitle = computed(() => {
  if (listViewMode.value === 'city') {
    return `${currentCityGroups.value.length} 城市 · ${filteredCount.value}家`;
  }
  if (activeDataset.value === 'sasac') return `中央企业 · ${filteredCount.value}家`;
  if (activeDataset.value === 'geoinfo') return `百强企业 · ${filteredCount.value}家`;
  if (activeDataset.value === 'webgis') return `重点样本 · ${filteredCount.value}家`;
  return `企业榜单 · ${filteredCount.value}家`;
});

const displayedCompanies = computed(() => {
  const start = (currentPage.value - 1) * pageSize;
  if (activeDataset.value === 'sasac') {
    return filteredSasacFeatures.value.slice(start, start + pageSize).map((f) => ({
      enterpriseId: f.get('enterpriseId'),
      sourceIndex: f.get('sourceIndex'),
      name: f.get('name'),
      city: f.get('city'),
      province: f.get('province'),
      industry: f.get('industry'),
      subsector: f.get('subsector'),
      remark: f.get('remark'),
    }));
  }
  if (activeDataset.value === 'geoinfo') {
    return filteredGeoinfoFeatures.value.slice(start, start + pageSize).map((f) => ({
      enterpriseId: f.get('enterpriseId'),
      rank: f.get('rank'),
      name: f.get('name'),
      city: f.get('city'),
      province: f.get('province'),
      category: f.get('category'),
      rawTrack: f.get('rawTrack'),
    }));
  }
  if (activeDataset.value === 'webgis') {
    const list = [...filteredWebgisFeatures.value];
    if (webgisSortBy.value === 'city') {
      list.sort((a, b) => a.get('city').localeCompare(b.get('city'), 'zh-CN'));
    } else if (webgisSortBy.value === 'tech') {
      list.sort((a, b) => a.get('techCategory').localeCompare(b.get('techCategory'), 'zh-CN'));
    } else if (webgisSortBy.value === 'geoinfo') {
      list.sort((a, b) => (a.get('geoinfoRank') || 999) - (b.get('geoinfoRank') || 999));
    } else if (webgisSortBy.value === 'zhengzhou') {
      list.sort((a, b) => Number(b.get('isZhengzhouRelated')) - Number(a.get('isZhengzhouRelated')));
    }
    return list.slice(start, start + pageSize).map((f) => ({
      enterpriseId: f.get('enterpriseId'),
      sourceIndex: f.get('sourceIndex'),
      name: f.get('name'),
      city: f.get('city'),
      rawCity: f.get('rawCity'),
      techCategory: f.get('techCategory'),
      regionRole: f.get('regionRole'),
      isDualCity: f.get('isDualCity'),
      isZhengzhouRelated: f.get('isZhengzhouRelated'),
      geoinfoRank: f.get('geoinfoRank'),
      hasGrowth: f.get('hasGrowth'),
    }));
  }
  return filteredTop500Features.value.slice(start, start + pageSize).map((f) => ({
    enterpriseId: f.get('enterpriseId'),
    rank: f.get('rank'),
    name: f.get('name'),
    city: f.get('city'),
    revenue: f.get('revenue'),
  }));
});

function formatRevenue(wanYuan) {
  const yi = wanYuan / 10000;
  return yi >= 10000 ? `${(yi / 10000).toFixed(2)} 万亿元` : `${yi.toFixed(1)} 亿元`;
}

function rankTagType(rank) {
  if (rank <= 50) return 'danger';
  if (rank <= 200) return 'warning';
  return 'primary';
}

function resetFilters() {
  if (activeDataset.value === 'top500') {
    selectedTier.value = 'all';
    selectedProvince.value = 'all';
  } else if (activeDataset.value === 'sasac') {
    selectedIndustry.value = 'all';
    selectedSasacCity.value = 'all';
  } else if (activeDataset.value === 'geoinfo') {
    selectedGeoinfoTier.value = 'all';
    selectedGeoinfoCategory.value = 'all';
    selectedGeoinfoProvince.value = 'all';
    selectedGeoinfoCity.value = 'all';
  } else {
    selectedWebgisRegion.value = 'all';
    selectedWebgisOverlap.value = 'all';
    selectedWebgisTech.value = 'all';
    selectedWebgisSource.value = 'all';
    selectedWebgisCity.value = 'all';
  }
  searchKeyword.value = '';
  selectedEnterpriseId.value = null;
  selectedCityId.value = null;
  currentPage.value = 1;
  closePopup();
}

function createTdtLayer(layerType, visible = false) {
  return new TileLayer({
    visible,
    preload: 1,
    source: new XYZ({
      url: `https://t{0-7}.tianditu.gov.cn/DataServer?T=${layerType}&x={x}&y={y}&l={z}&tk=${TDT_KEY}`,
      maxZoom: 18,
      cacheSize: 512,
      transition: 0,
      attributions: '数据来源：自然资源部 & NavInfo审图号：GS（2026）4921号',
    }),
  });
}

let map;
let popupOverlay;
let tdtVecLayer, tdtCvaLayer, tdtImgLayer, tdtCiaLayer;
let provinceSource, provinceLayer;
let top500CitySource, top500CityLayer;
let sasacCitySource, sasacCityLayer;
let geoinfoCitySource, geoinfoCityLayer;
let webgisCitySource, webgisCityLayer;
let cityCatalogLookup = null;
let provinceMetrics = { countByProv: {}, revByProv: {} };
let pointerMoveRaf = null;
let pendingPointerPixel = null;

const top500StyleCache = {};
const sasacStyleCache = {};
const geoinfoStyleCache = {};
const webgisStyleCache = {};

const provinceDefaultStyle = new Style({
  stroke: new Stroke({ color: 'rgba(30, 58, 138, 0.22)', width: 1 }),
});

function makeChoroplethSet(fills, strokeBase) {
  return fills.map(
    (color, idx) =>
      new Style({
        stroke: new Stroke({ color: strokeBase, width: 1 + idx * 0.1 }),
        fill: new Fill({ color }),
      })
  );
}

const top500CountChoropleth = makeChoroplethSet(
  [
    'rgba(219, 234, 254, 0.42)',
    'rgba(147, 197, 253, 0.48)',
    'rgba(96, 165, 250, 0.54)',
    'rgba(37, 99, 235, 0.58)',
    'rgba(30, 58, 138, 0.64)',
  ],
  'rgba(30, 64, 175, 0.35)'
);

const top500RevChoropleth = makeChoroplethSet(
  [
    'rgba(224, 231, 255, 0.38)',
    'rgba(165, 180, 252, 0.44)',
    'rgba(129, 140, 248, 0.5)',
    'rgba(79, 70, 229, 0.56)',
    'rgba(49, 46, 129, 0.62)',
  ],
  'rgba(55, 48, 163, 0.35)'
);

const geoinfoChoropleth = makeChoroplethSet(
  [
    'rgba(204, 251, 241, 0.42)',
    'rgba(153, 246, 228, 0.48)',
    'rgba(94, 234, 212, 0.54)',
    'rgba(20, 184, 166, 0.58)',
    'rgba(15, 118, 110, 0.64)',
  ],
  'rgba(15, 118, 110, 0.35)'
);

function ensureImgLayers() {
  if (tdtImgLayer || !map) return;
  tdtImgLayer = createTdtLayer('img_w', false);
  tdtCiaLayer = createTdtLayer('cia_w', false);
  const layers = map.getLayers();
  layers.insertAt(2, tdtImgLayer);
  layers.insertAt(3, tdtCiaLayer);
}

function refreshActiveBubbleLayer() {
  if (activeDataset.value === 'sasac') sasacCityLayer?.changed();
  else if (activeDataset.value === 'geoinfo') geoinfoCityLayer?.changed();
  else if (activeDataset.value === 'webgis') webgisCityLayer?.changed();
  else top500CityLayer?.changed();
}

function closePopup() {
  popupOverlay?.setPosition(undefined);
  popupData.value = null;
  if (selectedCityId.value) {
    selectedCityId.value = null;
    refreshActiveBubbleLayer();
  }
}

function openCityPopup(cityFeature, highlightId = null) {
  const dataset = cityFeature.get('dataset');
  const items = cityFeature.get('items') || [];
  selectedCityId.value = cityFeature.get('cityId');
  refreshActiveBubbleLayer();
  if (highlightId) {
    selectedEnterpriseId.value = highlightId;
  }

  if (dataset === 'top500') {
    popupData.value = {
      type: 'top500-city',
      cityId: cityFeature.get('cityId'),
      city: cityFeature.get('city'),
      province: cityFeature.get('province'),
      totalRevenue: cityFeature.get('totalRevenue'),
      top50Count: cityFeature.get('top50Count'),
      items,
    };
  } else if (dataset === 'sasac') {
    const counts = new Map();
    for (const item of items) {
      counts.set(item.industry, (counts.get(item.industry) || 0) + 1);
    }
    const industrySummary = [...counts.entries()]
      .sort((a, b) => b[1] - a[1])
      .map(([name, count]) => ({ name, count }));

    popupData.value = {
      type: 'sasac-city',
      cityId: cityFeature.get('cityId'),
      city: cityFeature.get('city'),
      province: cityFeature.get('province'),
      industrySummary,
      items,
    };
  } else if (dataset === 'geoinfo') {
    const counts = new Map();
    let top10Count = 0;
    for (const item of items) {
      if (item.rank <= 10) top10Count++;
      counts.set(item.category, (counts.get(item.category) || 0) + 1);
    }
    const categorySummary = [...counts.entries()]
      .sort((a, b) => b[1] - a[1])
      .map(([name, count]) => ({ name, count }));

    popupData.value = {
      type: 'geoinfo-city',
      cityId: cityFeature.get('cityId'),
      city: cityFeature.get('city'),
      province: cityFeature.get('province'),
      top10Count,
      categorySummary,
      items,
    };
  } else {
    const counts = new Map();
    for (const item of items) {
      counts.set(item.techCategory, (counts.get(item.techCategory) || 0) + 1);
    }
    const techSummary = [...counts.entries()]
      .sort((a, b) => b[1] - a[1])
      .map(([name, count]) => ({
        name,
        short: webgisTechShortMap[name] || name,
        count,
      }));

    const city = cityFeature.get('city');
    const zzEnterpriseItems =
      city === '郑州' ? items.filter((i) => i.regionRole === '郑州本地企业') : [];
    const zzOrgItems =
      city === '郑州' ? items.filter((i) => i.regionRole === '郑州重点机构') : [];
    const branchItems =
      city === '郑州'
        ? allWebgisFeatures.value
            .filter((f) => f.get('isDualCity'))
            .map((f) => ({
              enterpriseId: f.get('enterpriseId'),
              sourceIndex: f.get('sourceIndex'),
              name: f.get('name'),
              techCategory: f.get('techCategory'),
              geoinfoRank: f.get('geoinfoRank'),
              businessDirection: f.get('businessDirection'),
            }))
        : [];

    popupData.value = {
      type: 'webgis-city',
      cityId: cityFeature.get('cityId'),
      city,
      province: cityFeature.get('province'),
      techSummary,
      zzEnterpriseItems,
      zzOrgItems,
      branchItems,
      items,
    };
  }

  popupOverlay.setPosition(cityFeature.getGeometry().getCoordinates());

  if (highlightId) {
    nextTick(() => {
      const container = cityPopupScrollRef.value?.wrapRef;
      const activeEl = container?.querySelector(`[data-enterprise-id="${highlightId}"]`);
      activeEl?.scrollIntoView({ block: 'nearest' });
    });
  }
}

function selectPopupItem(enterpriseId) {
  selectedEnterpriseId.value = enterpriseId;
}

function toggleSidebar() {
  sidebarCollapsed.value = !sidebarCollapsed.value;
  setTimeout(() => {
    map?.updateSize();
  }, 260);
}

function getActiveCitySource() {
  if (activeDataset.value === 'sasac') return sasacCitySource;
  if (activeDataset.value === 'geoinfo') return geoinfoCitySource;
  if (activeDataset.value === 'webgis') return webgisCitySource;
  return top500CitySource;
}

function flyToCity(cityId, highlightId = null) {
  const source = getActiveCitySource();
  const cityFeature = source?.getFeatures().find((f) => f.get('cityId') === cityId);
  if (!cityFeature) return;
  const coords = cityFeature.getGeometry().getCoordinates();
  selectedCityId.value = cityId;
  if (!highlightId) selectedEnterpriseId.value = null;
  map.getView().animate({ center: coords, zoom: 9, duration: 550 });
  openCityPopup(cityFeature, highlightId);
  mobileSheetOpen.value = false;
}

function flyToEnterprise(enterpriseId) {
  let target = null;
  if (activeDataset.value === 'top500') {
    target =
      filteredTop500Features.value.find((f) => f.get('enterpriseId') === enterpriseId) ||
      allTop500Features.value.find((f) => f.get('enterpriseId') === enterpriseId);
  } else if (activeDataset.value === 'sasac') {
    target =
      filteredSasacFeatures.value.find((f) => f.get('enterpriseId') === enterpriseId) ||
      allSasacFeatures.value.find((f) => f.get('enterpriseId') === enterpriseId);
  } else if (activeDataset.value === 'geoinfo') {
    target =
      filteredGeoinfoFeatures.value.find((f) => f.get('enterpriseId') === enterpriseId) ||
      allGeoinfoFeatures.value.find((f) => f.get('enterpriseId') === enterpriseId);
  } else {
    target =
      filteredWebgisFeatures.value.find((f) => f.get('enterpriseId') === enterpriseId) ||
      allWebgisFeatures.value.find((f) => f.get('enterpriseId') === enterpriseId);
  }
  if (!target) return;
  flyToCity(target.get('cityId'), enterpriseId);
}

function focusZhengzhou() {
  if (!map) return;
  const zzFeature = webgisCitySource?.getFeatures().find((f) => f.get('city') === '郑州');
  const coords = zzFeature ? zzFeature.getGeometry().getCoordinates() : [113.6253, 34.7466];
  map.getView().animate({ center: coords, zoom: 8, duration: 550 });
  if (zzFeature) {
    openCityPopup(zzFeature);
  }
}

function resetNationalView() {
  closePopup();
  map?.getView().animate({ center: [104.5, 35.8], zoom: 4.5, duration: 500 });
}

function syncLayerVisibility() {
  if (!top500CityLayer || !sasacCityLayer || !geoinfoCityLayer || !webgisCityLayer) return;
  top500CityLayer.setVisible(activeDataset.value === 'top500');
  sasacCityLayer.setVisible(activeDataset.value === 'sasac');
  geoinfoCityLayer.setVisible(activeDataset.value === 'geoinfo');
  webgisCityLayer.setVisible(activeDataset.value === 'webgis');
  provinceLayer?.changed();
}

function applyTop500Filters(fitExtent = false) {
  const tier = tierOptions.find((t) => t.value === selectedTier.value) || tierOptions[0];
  const prov = selectedProvince.value || 'all';
  const kw = searchKeyword.value.trim().toLowerCase();

  const filtered = allTop500Features.value.filter((f) => {
    const r = f.get('rank');
    if (r < tier.min || r > tier.max) return false;
    if (prov !== 'all' && f.get('province') !== prov) return false;
    if (!kw) return true;
    return (
      f.get('name').toLowerCase().includes(kw) ||
      f.get('city').toLowerCase().includes(kw) ||
      (f.get('province') || '').toLowerCase().includes(kw) ||
      String(r) === kw
    );
  });

  currentPage.value = 1;
  filteredTop500Features.value = filtered;

  const countByProv = {};
  const revByProv = {};
  const groups = new Map();

  for (const f of filtered) {
    const p = f.get('province');
    const rev = f.get('revenue') || 0;
    const rank = f.get('rank');
    if (p && p !== '未知') {
      countByProv[p] = (countByProv[p] || 0) + 1;
      revByProv[p] = (revByProv[p] || 0) + rev;
    }
    const cityId = f.get('cityId');
    if (!cityId) continue;
    if (!groups.has(cityId)) {
      groups.set(cityId, {
        cityId,
        city: f.get('city'),
        province: f.get('province'),
        coordinates: f.getGeometry().getCoordinates(),
        totalRevenue: 0,
        top10Count: 0,
        top50Count: 0,
        items: [],
      });
    }
    const g = groups.get(cityId);
    g.totalRevenue += rev;
    if (rank <= 10) g.top10Count++;
    if (rank <= 50) g.top50Count++;
    g.items.push({
      enterpriseId: f.get('enterpriseId'),
      rank,
      name: f.get('name'),
      city: f.get('city'),
      province: f.get('province'),
      revenue: rev,
    });
  }

  provinceMetrics = { countByProv, revByProv };

  const cityFeatures = [];
  const cityList = [];
  for (const g of groups.values()) {
    g.items.sort((a, b) => a.rank - b.rank);
    cityList.push({
      cityId: g.cityId,
      city: g.city,
      province: g.province,
      count: g.items.length,
      totalRevenue: g.totalRevenue,
      top10Count: g.top10Count,
    });
    cityFeatures.push(
      new Feature({
        geometry: new Point(g.coordinates),
        dataset: 'top500',
        cityId: g.cityId,
        city: g.city,
        province: g.province,
        count: g.items.length,
        totalRevenue: g.totalRevenue,
        avgRevenue: g.totalRevenue / g.items.length,
        top10Count: g.top10Count,
        top50Count: g.top50Count,
        items: g.items,
      })
    );
  }

  cityList.sort((a, b) =>
    currentMode.value === 'revenue'
      ? b.totalRevenue - a.totalRevenue || b.count - a.count
      : b.count - a.count || b.totalRevenue - a.totalRevenue
  );
  top500CityGroups.value = cityList;

  top500CitySource.clear(true);
  top500CitySource.addFeatures(cityFeatures);
  provinceLayer?.changed();

  if (popupData.value?.type === 'top500-city') {
    const currentCityFeat = cityFeatures.find((cf) => cf.get('cityId') === popupData.value.cityId);
    if (currentCityFeat) {
      openCityPopup(currentCityFeat, selectedEnterpriseId.value);
    } else {
      closePopup();
    }
  }

  if (fitExtent && map) {
    if (prov === 'all') {
      map.getView().animate({ center: [104.5, 35.8], zoom: 4.5, duration: 500 });
    } else {
      const provFeat = provinceSource
        .getFeatures()
        .find((f) => (f.get('name') || '').startsWith(prov));
      const extent = provFeat
        ? provFeat.getGeometry().getExtent()
        : cityFeatures.length > 0
          ? top500CitySource.getExtent()
          : null;
      if (extent) {
        map.getView().fit(extent, { padding: [50, 50, 50, 50], duration: 500, maxZoom: 10 });
      }
    }
  }
}

function applySasacFilters(fitCity = false) {
  const ind = selectedIndustry.value || 'all';
  const city = selectedSasacCity.value || 'all';
  const kw = searchKeyword.value.trim().toLowerCase();

  const filtered = allSasacFeatures.value.filter((f) => {
    if (ind !== 'all' && f.get('industry') !== ind) return false;
    if (city !== 'all' && f.get('city') !== city) return false;
    if (!kw) return true;
    return (
      f.get('name').toLowerCase().includes(kw) ||
      f.get('city').toLowerCase().includes(kw) ||
      (f.get('industry') || '').toLowerCase().includes(kw) ||
      (f.get('subsector') || '').toLowerCase().includes(kw) ||
      String(f.get('sourceIndex')) === kw
    );
  });

  currentPage.value = 1;
  filteredSasacFeatures.value = filtered;

  const countByProv = {};
  const groups = new Map();
  for (const f of filtered) {
    const p = f.get('province');
    if (p) countByProv[p] = (countByProv[p] || 0) + 1;

    const cityId = f.get('cityId');
    if (!groups.has(cityId)) {
      groups.set(cityId, {
        cityId,
        city: f.get('city'),
        province: f.get('province'),
        coordinates: f.getGeometry().getCoordinates(),
        items: [],
      });
    }
    groups.get(cityId).items.push({
      enterpriseId: f.get('enterpriseId'),
      sourceIndex: f.get('sourceIndex'),
      name: f.get('name'),
      city: f.get('city'),
      province: f.get('province'),
      industry: f.get('industry'),
      subsector: f.get('subsector'),
      remark: f.get('remark'),
    });
  }
  provinceMetrics = { countByProv, revByProv: {} };

  const cityFeatures = [];
  const cityList = [];
  for (const g of groups.values()) {
    g.items.sort((a, b) => a.sourceIndex - b.sourceIndex);
    cityList.push({
      cityId: g.cityId,
      city: g.city,
      province: g.province,
      count: g.items.length,
      topIndustry: g.items[0]?.industry || '',
    });
    cityFeatures.push(
      new Feature({
        geometry: new Point(g.coordinates),
        dataset: 'sasac',
        cityId: g.cityId,
        city: g.city,
        province: g.province,
        count: g.items.length,
        items: g.items,
      })
    );
  }
  cityList.sort((a, b) => b.count - a.count || a.city.localeCompare(b.city, 'zh-CN'));
  sasacCityGroups.value = cityList;

  sasacCitySource.clear(true);
  sasacCitySource.addFeatures(cityFeatures);
  provinceLayer?.changed();

  if (popupData.value?.type === 'sasac-city') {
    const currentCityFeat = cityFeatures.find((cf) => cf.get('cityId') === popupData.value.cityId);
    if (currentCityFeat) {
      openCityPopup(currentCityFeat, selectedEnterpriseId.value);
    } else {
      closePopup();
    }
  }

  if (fitCity && map) {
    if (city === 'all') {
      map.getView().animate({ center: [104.5, 35.8], zoom: 4.5, duration: 500 });
    } else if (cityFeatures.length > 0) {
      map.getView().animate({
        center: cityFeatures[0].getGeometry().getCoordinates(),
        zoom: 9,
        duration: 500,
      });
    }
  }
}

function applyGeoinfoFilters(fitTarget = null) {
  const tier =
    geoinfoTierOptions.find((t) => t.value === selectedGeoinfoTier.value) || geoinfoTierOptions[0];
  const cat = selectedGeoinfoCategory.value || 'all';
  const prov = selectedGeoinfoProvince.value || 'all';
  const city = selectedGeoinfoCity.value || 'all';
  const kw = searchKeyword.value.trim().toLowerCase();

  const filtered = allGeoinfoFeatures.value.filter((f) => {
    const r = f.get('rank');
    if (r < tier.min || r > tier.max) return false;
    if (cat !== 'all' && f.get('category') !== cat) return false;
    if (prov !== 'all' && f.get('province') !== prov) return false;
    if (city !== 'all' && f.get('city') !== city) return false;
    if (!kw) return true;
    return (
      f.get('name').toLowerCase().includes(kw) ||
      f.get('city').toLowerCase().includes(kw) ||
      (f.get('province') || '').toLowerCase().includes(kw) ||
      (f.get('category') || '').toLowerCase().includes(kw) ||
      (f.get('rawTrack') || '').toLowerCase().includes(kw) ||
      String(r) === kw
    );
  });

  currentPage.value = 1;
  filteredGeoinfoFeatures.value = filtered;

  const countByProv = {};
  const groups = new Map();
  for (const f of filtered) {
    const p = f.get('province');
    if (p) countByProv[p] = (countByProv[p] || 0) + 1;

    const cityId = f.get('cityId');
    if (!groups.has(cityId)) {
      groups.set(cityId, {
        cityId,
        city: f.get('city'),
        province: f.get('province'),
        coordinates: f.getGeometry().getCoordinates(),
        items: [],
      });
    }
    groups.get(cityId).items.push({
      enterpriseId: f.get('enterpriseId'),
      rank: f.get('rank'),
      name: f.get('name'),
      city: f.get('city'),
      province: f.get('province'),
      category: f.get('category'),
      rawTrack: f.get('rawTrack'),
    });
  }
  provinceMetrics = { countByProv, revByProv: {} };

  const cityFeatures = [];
  const cityList = [];
  for (const g of groups.values()) {
    g.items.sort((a, b) => a.rank - b.rank);
    cityList.push({
      cityId: g.cityId,
      city: g.city,
      province: g.province,
      count: g.items.length,
      topRank: g.items[0].rank,
    });
    cityFeatures.push(
      new Feature({
        geometry: new Point(g.coordinates),
        dataset: 'geoinfo',
        cityId: g.cityId,
        city: g.city,
        province: g.province,
        count: g.items.length,
        topRank: g.items[0].rank,
        topName: g.items[0].name,
        items: g.items,
      })
    );
  }
  cityList.sort((a, b) => b.count - a.count || a.topRank - b.topRank);
  geoinfoCityGroups.value = cityList;

  geoinfoCitySource.clear(true);
  geoinfoCitySource.addFeatures(cityFeatures);
  provinceLayer?.changed();

  if (popupData.value?.type === 'geoinfo-city') {
    const currentCityFeat = cityFeatures.find((cf) => cf.get('cityId') === popupData.value.cityId);
    if (currentCityFeat) {
      openCityPopup(currentCityFeat, selectedEnterpriseId.value);
    } else {
      closePopup();
    }
  }

  if (fitTarget === 'city' && map) {
    if (city === 'all') {
      map.getView().animate({ center: [104.5, 35.8], zoom: 4.5, duration: 500 });
    } else if (cityFeatures.length > 0) {
      map.getView().animate({
        center: cityFeatures[0].getGeometry().getCoordinates(),
        zoom: 9,
        duration: 500,
      });
    }
  } else if (fitTarget === 'province' && map) {
    if (prov === 'all') {
      map.getView().animate({ center: [104.5, 35.8], zoom: 4.5, duration: 500 });
    } else {
      const provFeat = provinceSource
        .getFeatures()
        .find((f) => (f.get('name') || '').startsWith(prov));
      const extent = provFeat
        ? provFeat.getGeometry().getExtent()
        : cityFeatures.length > 0
          ? geoinfoCitySource.getExtent()
          : null;
      if (extent) {
        map.getView().fit(extent, { padding: [50, 50, 50, 50], duration: 500, maxZoom: 10 });
      }
    }
  }
}

function applyWebgisFilters(fitCity = false) {
  const reg = selectedWebgisRegion.value;
  const ov = selectedWebgisOverlap.value;
  const tech = selectedWebgisTech.value || 'all';
  const src = selectedWebgisSource.value || 'all';
  const city = selectedWebgisCity.value || 'all';
  const kw = searchKeyword.value.trim().toLowerCase();

  const filtered = allWebgisFeatures.value.filter((f) => {
    if (reg === 'zhengzhou' && !f.get('isZhengzhouRelated')) return false;
    if (reg === 'national' && f.get('isZhengzhouRelated')) return false;
    if (ov === 'overlap' && !f.get('isGeoinfoOverlap')) return false;
    if (ov === 'new' && f.get('isGeoinfoOverlap')) return false;
    if (tech !== 'all' && f.get('techCategory') !== tech) return false;
    if (src === 'geoinfo' && !f.get('isGeoinfoOverlap')) return false;
    if (src === 'growth' && !f.get('hasGrowth')) return false;
    if (src === 'survey2026' && !f.get('has2026Survey')) return false;
    if (src === 'new' && f.get('isGeoinfoOverlap')) return false;
    if (city !== 'all' && f.get('city') !== city) return false;
    if (!kw) return true;
    return (
      f.get('name').toLowerCase().includes(kw) ||
      f.get('rawCity').toLowerCase().includes(kw) ||
      f.get('techCategory').toLowerCase().includes(kw) ||
      (f.get('businessDirection') || '').toLowerCase().includes(kw) ||
      (f.get('rawFilterCategory') || '').toLowerCase().includes(kw)
    );
  });

  currentPage.value = 1;
  filteredWebgisFeatures.value = filtered;
  provinceMetrics = { countByProv: {}, revByProv: {} };

  const groups = new Map();
  for (const f of filtered) {
    const cityId = f.get('cityId');
    if (!groups.has(cityId)) {
      groups.set(cityId, {
        cityId,
        city: f.get('city'),
        province: f.get('province'),
        coordinates: f.getGeometry().getCoordinates(),
        techCounts: {},
        hasDualBranch: false,
        items: [],
      });
    }
    const g = groups.get(cityId);
    const t = f.get('techCategory');
    g.techCounts[t] = (g.techCounts[t] || 0) + 1;
    if (f.get('isDualCity')) g.hasDualBranch = true;
    g.items.push({
      enterpriseId: f.get('enterpriseId'),
      sourceIndex: f.get('sourceIndex'),
      name: f.get('name'),
      city: f.get('city'),
      rawCity: f.get('rawCity'),
      regionRole: f.get('regionRole'),
      techCategory: t,
      businessDirection: f.get('businessDirection'),
      geoinfoRank: f.get('geoinfoRank'),
      isDualCity: f.get('isDualCity'),
      hasGrowth: f.get('hasGrowth'),
    });
  }

  const cityFeatures = [];
  const cityList = [];
  for (const g of groups.values()) {
    g.items.sort((a, b) => a.sourceIndex - b.sourceIndex);
    const dominantTech =
      Object.entries(g.techCounts).sort((a, b) => b[1] - a[1])[0]?.[0] || '';
    cityList.push({
      cityId: g.cityId,
      city: g.city,
      province: g.province,
      count: g.items.length,
      dominantTech,
      hasDualBranch: g.hasDualBranch,
    });
    cityFeatures.push(
      new Feature({
        geometry: new Point(g.coordinates),
        dataset: 'webgis',
        cityId: g.cityId,
        city: g.city,
        province: g.province,
        count: g.items.length,
        dominantTech,
        hasDualBranch: g.hasDualBranch,
        items: g.items,
      })
    );
  }
  cityList.sort((a, b) => b.count - a.count || a.city.localeCompare(b.city, 'zh-CN'));
  webgisCityGroups.value = cityList;

  webgisCitySource.clear(true);
  webgisCitySource.addFeatures(cityFeatures);
  provinceLayer?.changed();

  if (popupData.value?.type === 'webgis-city') {
    const currentCityFeat = cityFeatures.find((cf) => cf.get('cityId') === popupData.value.cityId);
    if (currentCityFeat) {
      openCityPopup(currentCityFeat, selectedEnterpriseId.value);
    } else {
      closePopup();
    }
  }

  if (fitCity && map) {
    if (city === 'all') {
      map.getView().animate({ center: [104.5, 35.8], zoom: 4.5, duration: 500 });
    } else if (cityFeatures.length > 0) {
      map.getView().animate({
        center: cityFeatures[0].getGeometry().getCoordinates(),
        zoom: 9,
        duration: 500,
      });
    }
  }
}

watch(currentBasemap, (val) => {
  if (val === 'tdt-img') ensureImgLayers();
  tdtVecLayer.setVisible(val === 'tdt-vec');
  tdtCvaLayer.setVisible(val === 'tdt-vec');
  tdtImgLayer?.setVisible(val === 'tdt-img');
  tdtCiaLayer?.setVisible(val === 'tdt-img');
});

watch(currentMode, () => {
  if (activeDataset.value === 'top500') {
    top500CityGroups.value = [...top500CityGroups.value].sort((a, b) =>
      currentMode.value === 'revenue'
        ? b.totalRevenue - a.totalRevenue || b.count - a.count
        : b.count - a.count || b.totalRevenue - a.totalRevenue
    );
    top500CityLayer?.changed();
    provinceLayer?.changed();
  }
});

watch(activeDataset, async (nextDataset) => {
  closePopup();
  hoverTip.value = null;
  hoveredCityId = null;
  selectedEnterpriseId.value = null;
  selectedCityId.value = null;
  advancedFiltersOpen.value = false;
  mobileFiltersOpen.value = false;
  currentPage.value = 1;
  searchKeyword.value = '';

  if (nextDataset === 'top500') {
    selectedIndustry.value = 'all';
    selectedSasacCity.value = 'all';
    selectedGeoinfoTier.value = 'all';
    selectedGeoinfoCategory.value = 'all';
    selectedGeoinfoProvince.value = 'all';
    selectedGeoinfoCity.value = 'all';
    selectedWebgisRegion.value = 'all';
    selectedWebgisOverlap.value = 'all';
    selectedWebgisTech.value = 'all';
    selectedWebgisSource.value = 'all';
    selectedWebgisCity.value = 'all';
    selectedTier.value = 'all';
    selectedProvince.value = 'all';
    applyTop500Filters(false);
    syncLayerVisibility();
    map?.getView().animate({ center: [104.5, 35.8], zoom: 4.5, duration: 450 });
  } else if (nextDataset === 'sasac') {
    selectedTier.value = 'all';
    selectedProvince.value = 'all';
    selectedGeoinfoTier.value = 'all';
    selectedGeoinfoCategory.value = 'all';
    selectedGeoinfoProvince.value = 'all';
    selectedGeoinfoCity.value = 'all';
    selectedWebgisRegion.value = 'all';
    selectedWebgisOverlap.value = 'all';
    selectedWebgisTech.value = 'all';
    selectedWebgisSource.value = 'all';
    selectedWebgisCity.value = 'all';
    selectedIndustry.value = 'all';
    selectedSasacCity.value = 'all';
    syncLayerVisibility();
    if (!sasacLoaded.value) {
      await loadSasacEnterprises();
    } else {
      applySasacFilters(false);
    }
    map?.getView().animate({ center: [104.5, 35.8], zoom: 4.5, duration: 450 });
  } else if (nextDataset === 'geoinfo') {
    selectedTier.value = 'all';
    selectedProvince.value = 'all';
    selectedIndustry.value = 'all';
    selectedSasacCity.value = 'all';
    selectedWebgisRegion.value = 'all';
    selectedWebgisOverlap.value = 'all';
    selectedWebgisTech.value = 'all';
    selectedWebgisSource.value = 'all';
    selectedWebgisCity.value = 'all';
    selectedGeoinfoTier.value = 'all';
    selectedGeoinfoCategory.value = 'all';
    selectedGeoinfoProvince.value = 'all';
    selectedGeoinfoCity.value = 'all';
    syncLayerVisibility();
    if (!geoinfoLoaded.value) {
      await loadGeoinfoEnterprises();
    } else {
      applyGeoinfoFilters(null);
    }
    map?.getView().animate({ center: [104.5, 35.8], zoom: 4.5, duration: 450 });
  } else {
    selectedTier.value = 'all';
    selectedProvince.value = 'all';
    selectedIndustry.value = 'all';
    selectedSasacCity.value = 'all';
    selectedGeoinfoTier.value = 'all';
    selectedGeoinfoCategory.value = 'all';
    selectedGeoinfoProvince.value = 'all';
    selectedGeoinfoCity.value = 'all';
    selectedWebgisRegion.value = 'all';
    selectedWebgisOverlap.value = 'all';
    selectedWebgisTech.value = 'all';
    selectedWebgisSource.value = 'all';
    selectedWebgisCity.value = 'all';
    syncLayerVisibility();
    if (!webgisLoaded.value) {
      await loadWebgisEnterprises();
    } else {
      applyWebgisFilters(false);
    }
    map?.getView().animate({ center: [104.5, 35.8], zoom: 4.5, duration: 450 });
  }
});

watch(selectedTier, () => {
  if (activeDataset.value === 'top500') applyTop500Filters(false);
});
watch(selectedProvince, () => {
  if (activeDataset.value === 'top500') {
    closePopup();
    applyTop500Filters(true);
  }
});
watch(selectedIndustry, () => {
  if (activeDataset.value === 'sasac') applySasacFilters(false);
});
watch(selectedSasacCity, () => {
  if (activeDataset.value === 'sasac') {
    closePopup();
    applySasacFilters(true);
  }
});
watch(selectedGeoinfoTier, () => {
  if (activeDataset.value === 'geoinfo') applyGeoinfoFilters(null);
});
watch(selectedGeoinfoCategory, () => {
  if (activeDataset.value === 'geoinfo') applyGeoinfoFilters(null);
});
watch(selectedGeoinfoProvince, () => {
  if (activeDataset.value === 'geoinfo') {
    closePopup();
    applyGeoinfoFilters('province');
  }
});
watch(selectedGeoinfoCity, () => {
  if (activeDataset.value === 'geoinfo') {
    closePopup();
    applyGeoinfoFilters('city');
  }
});
watch(webgisMode, () => {
  if (activeDataset.value === 'webgis') {
    webgisCityLayer?.changed();
  }
});
watch([selectedWebgisRegion, selectedWebgisOverlap, selectedWebgisTech, selectedWebgisSource], () => {
  if (activeDataset.value === 'webgis') applyWebgisFilters(false);
});
watch(selectedWebgisCity, () => {
  if (activeDataset.value === 'webgis') {
    closePopup();
    applyWebgisFilters(true);
  }
});

let searchTimer = null;
watch(searchKeyword, () => {
  if (searchTimer) clearTimeout(searchTimer);
  searchTimer = setTimeout(() => {
    if (activeDataset.value === 'top500') {
      applyTop500Filters(false);
    } else if (activeDataset.value === 'sasac') {
      applySasacFilters(false);
    } else if (activeDataset.value === 'geoinfo') {
      applyGeoinfoFilters(null);
    } else {
      applyWebgisFilters(false);
    }
  }, 150);
});

async function ensureCityCatalog() {
  if (cityCatalogLookup) return cityCatalogLookup;
  const res = await fetch(`${import.meta.env.BASE_URL}data/city-catalog.json`);
  if (!res.ok) throw new Error(`HTTP ${res.status} ${res.statusText}`);
  const catalog = await res.json();
  const lookup = new Map();
  for (const entry of catalog) {
    lookup.set(entry.city, entry);
    if (Array.isArray(entry.aliases)) {
      for (const alias of entry.aliases) lookup.set(alias, entry);
    }
  }
  cityCatalogLookup = lookup;
  return lookup;
}

async function loadTop500Companies() {
  top500Loading.value = true;
  top500LoadError.value = '';
  try {
    const [res, catalog] = await Promise.all([
      fetch(`${import.meta.env.BASE_URL}data/companies.geojson`),
      ensureCityCatalog(),
    ]);
    if (!res.ok) {
      throw new Error(`HTTP ${res.status} ${res.statusText}`);
    }
    const geojson = await res.json();
    const features = formatGeoJSON.readFeatures(geojson);
    features.forEach((f) => {
      const rank = f.get('rank');
      const city = f.get('city');
      const entry = catalog.get(city);
      f.set('enterpriseId', `top500:${rank}`);
      f.set('dataset', 'top500');
      f.set('sourceIndex', rank);
      if (entry) {
        f.set('cityId', entry.cityId);
        f.set('province', entry.province);
        f.setGeometry(new Point(entry.coordinates));
      } else {
        f.set('cityId', `c_${city || 'unknown'}`);
      }
    });
    allTop500Features.value = features;

    const provCounts = {};
    features.forEach((f) => {
      const p = f.get('province') || '其他';
      provCounts[p] = (provCounts[p] || 0) + 1;
    });
    provinceOptions.value = Object.entries(provCounts)
      .sort((a, b) => b[1] - a[1])
      .map(([name, count]) => ({ name, count }));

    applyTop500Filters(false);
  } catch (err) {
    console.error('Failed to load companies.geojson:', err);
    top500LoadError.value = err?.message || '网络请求失败，请检查网络连接后重试';
  } finally {
    top500Loading.value = false;
  }
}

async function loadSasacEnterprises() {
  sasacLoading.value = true;
  sasacLoadError.value = '';
  try {
    const res = await fetch(`${import.meta.env.BASE_URL}data/sasac-central-enterprises.geojson`);
    if (!res.ok) {
      throw new Error(`HTTP ${res.status} ${res.statusText}`);
    }
    const geojson = await res.json();
    const features = formatGeoJSON.readFeatures(geojson);
    features.sort((a, b) => a.get('sourceIndex') - b.get('sourceIndex'));
    allSasacFeatures.value = features;

    const indCounts = {};
    const cityCounts = {};
    features.forEach((f) => {
      const ind = f.get('industry') || '其他';
      const city = f.get('city') || '未知';
      indCounts[ind] = (indCounts[ind] || 0) + 1;
      cityCounts[city] = (cityCounts[city] || 0) + 1;
    });

    industryOptions.value = Object.entries(indCounts)
      .sort((a, b) => b[1] - a[1])
      .map(([name, count]) => ({ name, count }));

    sasacCityOptions.value = Object.entries(cityCounts)
      .sort((a, b) => b[1] - a[1])
      .map(([name, count]) => ({ name, count }));

    sasacLoaded.value = true;
    applySasacFilters(false);
  } catch (err) {
    console.error('Failed to load sasac-central-enterprises.geojson:', err);
    sasacLoadError.value = err?.message || '网络请求失败，请检查网络连接后重试';
  } finally {
    sasacLoading.value = false;
  }
}

async function loadGeoinfoEnterprises() {
  geoinfoLoading.value = true;
  geoinfoLoadError.value = '';
  try {
    const res = await fetch(`${import.meta.env.BASE_URL}data/geoinfo-top100.geojson`);
    if (!res.ok) {
      throw new Error(`HTTP ${res.status} ${res.statusText}`);
    }
    const geojson = await res.json();
    const features = formatGeoJSON.readFeatures(geojson);
    features.sort((a, b) => a.get('rank') - b.get('rank'));
    allGeoinfoFeatures.value = features;

    const catCounts = {};
    const provCounts = {};
    const cityCounts = {};
    features.forEach((f) => {
      const cat = f.get('category') || '其他';
      const prov = f.get('province') || '其他';
      const city = f.get('city') || '未知';
      catCounts[cat] = (catCounts[cat] || 0) + 1;
      provCounts[prov] = (provCounts[prov] || 0) + 1;
      cityCounts[city] = (cityCounts[city] || 0) + 1;
    });

    geoinfoCategoryOptions.value = Object.entries(catCounts)
      .sort((a, b) => b[1] - a[1])
      .map(([name, count]) => ({ name, count }));

    geoinfoProvinceOptions.value = Object.entries(provCounts)
      .sort((a, b) => b[1] - a[1])
      .map(([name, count]) => ({ name, count }));

    geoinfoCityOptions.value = Object.entries(cityCounts)
      .sort((a, b) => b[1] - a[1])
      .map(([name, count]) => ({ name, count }));

    geoinfoLoaded.value = true;
    applyGeoinfoFilters(null);
  } catch (err) {
    console.error('Failed to load geoinfo-top100.geojson:', err);
    geoinfoLoadError.value = err?.message || '网络请求失败，请检查网络连接后重试';
  } finally {
    geoinfoLoading.value = false;
  }
}

async function loadWebgisEnterprises() {
  webgisLoading.value = true;
  webgisLoadError.value = '';
  try {
    const res = await fetch(`${import.meta.env.BASE_URL}data/webgis-focus.geojson`);
    if (!res.ok) {
      throw new Error(`HTTP ${res.status} ${res.statusText}`);
    }
    const geojson = await res.json();
    const features = formatGeoJSON.readFeatures(geojson);
    features.sort((a, b) => a.get('sourceIndex') - b.get('sourceIndex'));
    allWebgisFeatures.value = features;

    const techCounts = {};
    const cityCounts = {};
    features.forEach((f) => {
      const t = f.get('techCategory') || '其他';
      const c = f.get('city') || '未知';
      techCounts[t] = (techCounts[t] || 0) + 1;
      cityCounts[c] = (cityCounts[c] || 0) + 1;
    });

    webgisTechOptions.value = Object.entries(techCounts)
      .sort((a, b) => b[1] - a[1])
      .map(([name, count]) => ({ name, count }));

    webgisCityOptions.value = Object.entries(cityCounts)
      .sort((a, b) => b[1] - a[1])
      .map(([name, count]) => ({ name, count }));

    webgisLoaded.value = true;
    applyWebgisFilters(false);
  } catch (err) {
    console.error('Failed to load webgis-focus.geojson:', err);
    webgisLoadError.value = err?.message || '网络请求失败，请检查网络连接后重试';
  } finally {
    webgisLoading.value = false;
  }
}

function retryCurrentLoad() {
  if (activeDataset.value === 'sasac') {
    loadSasacEnterprises();
  } else if (activeDataset.value === 'geoinfo') {
    loadGeoinfoEnterprises();
  } else if (activeDataset.value === 'webgis') {
    loadWebgisEnterprises();
  } else {
    loadTop500Companies();
  }
}

function handleKeydown(e) {
  if (e.key === 'Escape') {
    closePopup();
  }
}

onUnmounted(() => {
  if (searchTimer) clearTimeout(searchTimer);
  if (pointerMoveRaf !== null) cancelAnimationFrame(pointerMoveRaf);
  window.removeEventListener('keydown', handleKeydown);
});

onMounted(() => {
  tdtVecLayer = createTdtLayer('vec_w', true);
  tdtCvaLayer = createTdtLayer('cva_w', true);

  top500CitySource = new VectorSource();
  sasacCitySource = new VectorSource();
  geoinfoCitySource = new VectorSource();
  webgisCitySource = new VectorSource();

  provinceSource = new VectorSource({
    url: `${import.meta.env.BASE_URL}data/china-provinces.topojson`,
    format: new TopoJSON(),
  });

  provinceLayer = new VectorLayer({
    source: provinceSource,
    updateWhileAnimating: true,
    updateWhileInteracting: true,
    style: (feature) => {
      const provName = feature.get('name') || '';
      const { countByProv, revByProv } = provinceMetrics;

      if (activeDataset.value === 'top500') {
        if (currentMode.value === 'count') {
          return provinceDefaultStyle;
        }
        if (currentMode.value === 'revenue') {
          let rev = 0;
          for (const [p, r] of Object.entries(revByProv)) {
            if (provName.startsWith(p)) {
              rev = r;
              break;
            }
          }
          if (rev <= 0) return provinceDefaultStyle;
          const wanYi = rev / 100000000;
          if (wanYi >= 25) return top500RevChoropleth[4];
          if (wanYi >= 10) return top500RevChoropleth[3];
          if (wanYi >= 3) return top500RevChoropleth[2];
          if (wanYi >= 1) return top500RevChoropleth[1];
          return top500RevChoropleth[0];
        }

        let count = 0;
        for (const [p, c] of Object.entries(countByProv)) {
          if (provName.startsWith(p)) {
            count = c;
            break;
          }
        }
        if (count >= 51) return top500CountChoropleth[4];
        if (count >= 26) return top500CountChoropleth[3];
        if (count >= 11) return top500CountChoropleth[2];
        if (count >= 4) return top500CountChoropleth[1];
        if (count >= 1) return top500CountChoropleth[0];
        return provinceDefaultStyle;
      }

      if (activeDataset.value === 'geoinfo') {
        let count = 0;
        for (const [p, c] of Object.entries(countByProv)) {
          if (provName.startsWith(p)) {
            count = c;
            break;
          }
        }
        if (count >= 13) return geoinfoChoropleth[4];
        if (count >= 7) return geoinfoChoropleth[3];
        if (count >= 4) return geoinfoChoropleth[2];
        if (count >= 2) return geoinfoChoropleth[1];
        if (count >= 1) return geoinfoChoropleth[0];
      }

      return provinceDefaultStyle;
    },
  });

  top500CityLayer = new VectorLayer({
    source: top500CitySource,
    visible: true,
    style: (feature, resolution) => {
      const count = feature.get('count') || 1;
      const city = feature.get('city') || '';
      const cityId = feature.get('cityId');
      const totalRev = feature.get('totalRevenue') || 0;
      const hasTop10 = (feature.get('top10Count') || 0) > 0;
      const isHighlighted = cityId === hoveredCityId || cityId === selectedCityId.value;
      const mode = currentMode.value;
      const showLabel = isHighlighted || MAJOR_CITIES.has(city) || resolution < 0.014;
      const revTier =
        totalRev >= 1500000000
          ? 4
          : totalRev >= 500000000
            ? 3
            : totalRev >= 200000000
              ? 2
              : totalRev >= 50000000
                ? 1
                : 0;
      const key = `${city}-${count}-${mode === 'revenue' ? revTier : 'c'}-${isHighlighted && hasTop10 ? 's' : 'n'}-${showLabel ? 'lbl' : 'num'}-${isHighlighted ? 'hi' : 'lo'}`;
      if (!top500StyleCache[key]) {
        const radius = count === 1 ? 7 : Math.min(24, Math.max(8, 6.5 + Math.sqrt(count) * 1.95));
        const revColors = [
          'rgba(96, 165, 250, 0.88)',
          'rgba(59, 130, 246, 0.9)',
          'rgba(79, 70, 229, 0.9)',
          'rgba(67, 56, 202, 0.92)',
          'rgba(49, 46, 129, 0.94)',
        ];
        const fillColor =
          mode === 'revenue'
            ? revColors[revTier]
            : count >= 20
              ? 'rgba(29, 78, 216, 0.92)'
              : count >= 5
                ? 'rgba(37, 99, 235, 0.9)'
                : 'rgba(59, 130, 246, 0.88)';
        const styles = [
          new Style({
            image: new CircleStyle({
              radius,
              fill: new Fill({ color: fillColor }),
              stroke: new Stroke({ color: isHighlighted ? '#facc15' : '#ffffff', width: isHighlighted ? 2.5 : 1.5 }),
            }),
            text:
              count > 1
                ? new Text({
                    text: String(count),
                    fill: new Fill({ color: '#ffffff' }),
                    font: `bold ${count >= 20 ? 12.5 : 11}px sans-serif`,
                  })
                : undefined,
          }),
        ];
        if (isHighlighted && hasTop10) {
          styles.push(
            new Style({
              text: new Text({
                text: '★',
                offsetX: radius * 0.72,
                offsetY: -radius * 0.72,
                font: 'bold 11px sans-serif',
                fill: new Fill({ color: '#facc15' }),
                stroke: new Stroke({ color: '#78350f', width: 2 }),
              }),
            })
          );
        }
        if (showLabel) {
          styles.push(
            new Style({
              text: new Text({
                text: count > 1 ? `${city} (${count})` : city,
                offsetY: radius + 10,
                font: `${isHighlighted ? 700 : 600} 11px "PingFang SC", "Microsoft YaHei", sans-serif`,
                fill: new Fill({ color: '#1e3a8a' }),
                stroke: new Stroke({ color: '#ffffff', width: 3 }),
              }),
            })
          );
        }
        top500StyleCache[key] = styles;
      }
      return top500StyleCache[key];
    },
  });

  sasacCityLayer = new VectorLayer({
    source: sasacCitySource,
    visible: false,
    style: (feature, resolution) => {
      const count = feature.get('count') || 1;
      const city = feature.get('city') || '';
      const cityId = feature.get('cityId');
      const isHighlighted = cityId === hoveredCityId || cityId === selectedCityId.value;
      const showCityLabel = isHighlighted || MAJOR_CITIES.has(city) || resolution < 0.014;
      const key = `${city}-${count}-${showCityLabel ? 'lbl' : 'num'}-${isHighlighted ? 'hi' : 'lo'}`;
      if (!sasacStyleCache[key]) {
        const radius = count === 1 ? 7.5 : Math.min(24, Math.max(8.5, 7 + Math.sqrt(count) * 2.0));
        const fillColor =
          count >= 20
            ? 'rgba(194, 65, 12, 0.92)'
            : count >= 3
              ? 'rgba(234, 88, 12, 0.9)'
              : 'rgba(249, 115, 22, 0.88)';
        const styles = [
          new Style({
            image: new CircleStyle({
              radius,
              fill: new Fill({ color: fillColor }),
              stroke: new Stroke({ color: isHighlighted ? '#0f172a' : '#ffffff', width: isHighlighted ? 2.5 : 1.5 }),
            }),
            text:
              count > 1
                ? new Text({
                    text: String(count),
                    fill: new Fill({ color: '#ffffff' }),
                    font: `bold ${count >= 20 ? 12.5 : 11}px sans-serif`,
                  })
                : undefined,
          }),
        ];
        if (showCityLabel) {
          styles.push(
            new Style({
              text: new Text({
                text: count > 1 ? `${city} (${count})` : city,
                offsetY: radius + 10,
                font: '600 11px "PingFang SC", "Microsoft YaHei", sans-serif',
                fill: new Fill({ color: '#9a3412' }),
                stroke: new Stroke({ color: '#ffffff', width: 3 }),
              }),
            })
          );
        }
        sasacStyleCache[key] = styles;
      }
      return sasacStyleCache[key];
    },
  });

  geoinfoCityLayer = new VectorLayer({
    source: geoinfoCitySource,
    visible: false,
    style: (feature, resolution) => {
      const count = feature.get('count') || 1;
      const city = feature.get('city') || '';
      const cityId = feature.get('cityId');
      const isHighlighted = cityId === hoveredCityId || cityId === selectedCityId.value;
      const showCityLabel = isHighlighted || MAJOR_CITIES.has(city) || resolution < 0.014;
      const key = `${city}-${count}-${showCityLabel ? 'lbl' : 'num'}-${isHighlighted ? 'hi' : 'lo'}`;
      if (!geoinfoStyleCache[key]) {
        const radius = count === 1 ? 7.5 : Math.min(24, Math.max(8.5, 7 + Math.sqrt(count) * 2.6));
        const fillColor =
          count >= 10
            ? 'rgba(15, 118, 110, 0.92)'
            : count >= 4
              ? 'rgba(13, 148, 136, 0.9)'
              : 'rgba(20, 184, 166, 0.88)';
        const styles = [
          new Style({
            image: new CircleStyle({
              radius,
              fill: new Fill({ color: fillColor }),
              stroke: new Stroke({ color: isHighlighted ? '#0f172a' : '#ffffff', width: isHighlighted ? 2.5 : 1.5 }),
            }),
            text:
              count > 1
                ? new Text({
                    text: String(count),
                    fill: new Fill({ color: '#ffffff' }),
                    font: `bold ${count >= 10 ? 12.5 : 11}px sans-serif`,
                  })
                : undefined,
          }),
        ];
        if (showCityLabel) {
          styles.push(
            new Style({
              text: new Text({
                text: count > 1 ? `${city} (${count})` : city,
                offsetY: radius + 10,
                font: '600 11px "PingFang SC", "Microsoft YaHei", sans-serif',
                fill: new Fill({ color: '#115e59' }),
                stroke: new Stroke({ color: '#ffffff', width: 3 }),
              }),
            })
          );
        }
        geoinfoStyleCache[key] = styles;
      }
      return geoinfoStyleCache[key];
    },
  });

  webgisCityLayer = new VectorLayer({
    source: webgisCitySource,
    visible: false,
    style: (feature, resolution) => {
      const count = feature.get('count') || 1;
      const city = feature.get('city') || '';
      const cityId = feature.get('cityId');
      const isHighlighted = cityId === hoveredCityId || cityId === selectedCityId.value;
      const mode = webgisMode.value;
      const domTech = feature.get('dominantTech') || '';
      const hasDualBranch = Boolean(feature.get('hasDualBranch'));
      const showLabel = isHighlighted || count >= 3 || resolution < 0.014;
      const key = `${city}-${count}-${mode}-${mode === 'tech' ? domTech : ''}-${hasDualBranch ? 'b' : 'n'}-${showLabel ? 'lbl' : 'num'}-${isHighlighted ? 'hi' : 'lo'}`;
      if (!webgisStyleCache[key]) {
        const radius = count === 1 ? 7.5 : Math.min(24, Math.max(8.5, 7 + Math.sqrt(count) * 3.0));
        const fillColor =
          mode === 'tech'
            ? webgisTechColorMap[domTech] || '#0284c7'
            : city === '郑州'
              ? 'rgba(234, 88, 12, 0.92)'
              : 'rgba(2, 132, 199, 0.9)';
        const strokeColor =
          isHighlighted
            ? '#0f172a'
            : mode === 'region' && hasDualBranch
              ? '#f97316'
              : '#ffffff';
        const strokeWidth = isHighlighted ? 2.5 : mode === 'region' && hasDualBranch ? 2.5 : 1.5;
        const styles = [
          new Style({
            image: new CircleStyle({
              radius,
              fill: new Fill({ color: fillColor }),
              stroke: new Stroke({ color: strokeColor, width: strokeWidth }),
            }),
            text:
              count > 1
                ? new Text({
                    text: String(count),
                    fill: new Fill({ color: '#ffffff' }),
                    font: `bold ${count >= 10 ? 12.5 : 11}px sans-serif`,
                  })
                : undefined,
          }),
        ];
        if (showLabel) {
          const labelText =
            city === '郑州'
              ? `郑州 (${count})`
              : count > 1
                ? `${city} (${count})`
                : city;
          styles.push(
            new Style({
              text: new Text({
                text: labelText,
                offsetY: radius + 10,
                font: '600 11px "PingFang SC", "Microsoft YaHei", sans-serif',
                fill: new Fill({ color: city === '郑州' ? '#9a3412' : '#0f172a' }),
                stroke: new Stroke({ color: '#ffffff', width: 3 }),
              }),
            })
          );
        }
        webgisStyleCache[key] = styles;
      }
      return webgisStyleCache[key];
    },
  });

  popupOverlay = new Overlay({
    element: popupRef.value,
    autoPan: { animation: { duration: 250 }, margin: 40 },
  });

  map = new OlMap({
    target: mapRef.value,
    layers: [
      tdtVecLayer,
      tdtCvaLayer,
      provinceLayer,
      top500CityLayer,
      sasacCityLayer,
      geoinfoCityLayer,
      webgisCityLayer,
    ],
    overlays: [popupOverlay],
    interactions: defaultInteractions({ onFocusOnly: false }),
    controls: defaultControls({ attributionOptions: { collapsible: true } }).extend([
      new ScaleLine({ units: 'metric' }),
      new FullScreen({ source: appShellRef.value }),
      new MousePosition({
        coordinateFormat: createStringXY(4),
        projection: 'EPSG:4326',
        wrapX: true,
        placeholder: '',
      }),
    ]),
    view: new View({
      center: [104.5, 35.8],
      zoom: 4.5,
      minZoom: 3,
      maxZoom: 18,
    }),
  });

  const activeCityLayerFilter = (layer) => {
    if (activeDataset.value === 'sasac') return layer === sasacCityLayer;
    if (activeDataset.value === 'geoinfo') return layer === geoinfoCityLayer;
    if (activeDataset.value === 'webgis') return layer === webgisCityLayer;
    return layer === top500CityLayer;
  };

  map.on('singleclick', (evt) => {
    const hit = map.forEachFeatureAtPixel(evt.pixel, (f) => f, {
      layerFilter: activeCityLayerFilter,
    });
    if (!hit || !hit.get('cityId') || !Array.isArray(hit.get('items'))) {
      closePopup();
      return;
    }
    openCityPopup(hit);
  });

  map.on('pointermove', (evt) => {
    if (evt.dragging) return;
    pendingPointerPixel = evt.pixel;
    if (pointerMoveRaf !== null) return;
    pointerMoveRaf = requestAnimationFrame(() => {
      pointerMoveRaf = null;
      if (!pendingPointerPixel || !map) return;
      const hit = map.forEachFeatureAtPixel(pendingPointerPixel, (f) => f, {
        layerFilter: activeCityLayerFilter,
      });
      const nextCityId = hit && hit.get('cityId') ? hit.get('cityId') : null;
      if (nextCityId !== hoveredCityId) {
        hoveredCityId = nextCityId;
        refreshActiveBubbleLayer();
      }
      map.getTargetElement().style.cursor = nextCityId ? 'pointer' : '';
      if (!nextCityId) {
        if (hoverTip.value) hoverTip.value = null;
        return;
      }
      const dataset = hit.get('dataset');
      if (dataset === 'top500') {
        const count = hit.get('count');
        const totalRev = formatRevenue(hit.get('totalRevenue'));
        const avgRev = formatRevenue(hit.get('avgRevenue'));
        const top10 = hit.get('top10Count');
        hoverTip.value = {
          city: hit.get('city'),
          primary: `${count} 家企业 · 总营收 ${totalRev}`,
          secondary: `均营收 ${avgRev}${top10 > 0 ? ` · 前10共 ${top10} 家` : ''}`,
        };
      } else if (dataset === 'sasac') {
        hoverTip.value = {
          city: hit.get('city'),
          primary: `${hit.get('count')} 家中央企业`,
          secondary: hit.get('province'),
        };
      } else if (dataset === 'geoinfo') {
        hoverTip.value = {
          city: hit.get('city'),
          primary: `${hit.get('count')} 家百强企业`,
          secondary: `最高 #${hit.get('topRank')} ${hit.get('topName')}`,
        };
      } else {
        const city = hit.get('city');
        const domTech = hit.get('dominantTech');
        hoverTip.value = {
          city,
          primary: `${hit.get('count')} 家重点样本${city === '郑州' ? '（另有1家分支）' : ''}`,
          secondary: `主导方向：${webgisTechShortMap[domTech] || domTech}`,
        };
      }
    });
  });

  window.addEventListener('keydown', handleKeydown);
  mapRef.value?.focus({ preventScroll: true });
  loadTop500Companies();
});
</script>
