<template>
  <div class="right-menu-wrapper">
    <div class="right-menu-margin">
      <div class="right-menu-title">目录</div>
      <div class="right-menu-content">
        <div
          :class="[
            'right-menu-item',
            'level' + item.level,
            { active: item.slug === hashText }
          ]"
          v-for="(item, i) in headers"
          :key="i"
        >
          <a :href="'#' + item.slug">{{ item.title }}</a>
        </div>
      </div>
    </div>
  </div>
</template>


<script>
export default {
  data() {
    return {
      headers: [],  // 當前文章的標題列表
      hashText: ''  // 當前激活標題的 slug，用於控制右側目錄高亮
    }
  },

  mounted() {
    // 初始化文章標題及當前錨點
    this.getHeadersData()
    this.getHashText()

    // 監聽頁面滾動，動態更新右側目錄的高亮狀態
    // passive: true 表示不會阻止瀏覽器的默認滾動行為
    window.addEventListener('scroll', this.updateActiveHeader, {
      passive: true
    })

    // 等待頁面 DOM 渲染完成後，再判斷當前應激活的標題
    this.$nextTick(() => {
      this.updateActiveHeader()
    })
  },

  beforeDestroy() {
    // 組件銷毀時移除滾動監聽，避免內存洩漏
    window.removeEventListener('scroll', this.updateActiveHeader)
  },

  watch: {
    // 路由發生變化時，重新獲取新文章的標題列表
    $route() {
      this.headers = this.$page.headers || []
      this.getHashText()

      // 等待新頁面的 DOM 渲染完成後，重新計算高亮標題
      this.$nextTick(() => {
        this.updateActiveHeader()
      })
    }
  },

  methods: {
    // 獲取當前文章的標題數據
    getHeadersData() {
      this.headers = this.$page.headers || []
    },

    // 獲取 URL 中的錨點，並解碼為實際標題 slug
    getHashText() {
      this.hashText = decodeURIComponent(
        window.location.hash.slice(1)
      )
    },

    // 根據頁面滾動位置，動態更新右側目錄的激活項目
    updateActiveHeader() {
      // 沒有標題時無須進行判斷
      if (!this.headers.length) return

      // 設定激活判斷基準線：
      // 標題頂部距離視口頂端不超過 8px 時，視為已經到達當前閱讀位置
      const offset = 8

      // 默認激活第一個標題，適用於尚未滾動到任何標題的情況
      let activeHeader = this.headers[0]

      // 按照文章標題的排列順序，逐一檢查其在視口中的位置
      for (const item of this.headers) {
        const el = document.getElementById(item.slug)

        // 如果找不到對應的 DOM 元素，跳過該標題
        if (!el) continue

        // 獲取標題頂部相對於瀏覽器視口頂端的距離
        const top = el.getBoundingClientRect().top

        // 標題頂部越過判斷基準線，表示已經到達該標題
        if (top <= offset) {
          activeHeader = item
        } else {
          // 後續標題尚未到達基準線，無須繼續檢查
          break
        }
      }

      // 特殊情況：滾動到文章最底部時，激活最後一個標題
      // 因為最後一個標題可能受文章剩餘高度限制，
      // 無法真正滾動到視口頂端附近
      const scrollBottom =
        window.scrollY + window.innerHeight

      const pageHeight =
        document.documentElement.scrollHeight

      if (scrollBottom >= pageHeight - 2) {
        activeHeader = this.headers[this.headers.length - 1]
      }

      // 更新激活標題的 slug，Vue 會自動更新目錄中的 active 樣式
      this.hashText = activeHeader.slug
    }
  }
}
</script>


<style lang='stylus'>
.theme-style-line
  .right-menu-wrapper
    .right-menu-margin
      border-left 1px solid var(--borderColor)
.right-menu-wrapper
  width $rightMenuWidth
  float right
  margin-right -($rightMenuWidth + 55px)
  // margin-top -($navbarHeight *2 + 1.5rem)
  position sticky
  top 0
  font-size 0.8rem
  .right-menu-margin
    margin-top: ($navbarHeight + 1rem)
    border-radius 3px
    overflow hidden
  .right-menu-title
    padding 10px 15px 0 15px
    background var(--mainBg)
    font-size 1rem
    &:after
      content ''
      display block
      width 100%
      height 1px
      background var(--borderColor)
      margin-top 10px
  .right-menu-content
    max-height 80vh
    position relative
    overflow hidden
    background var(--mainBg)
    padding 4px 3px 4px 0
    &::-webkit-scrollbar
      width 3px
      height 3px
    &::-webkit-scrollbar-track-piece
      background none
    &::-webkit-scrollbar-thumb:vertical
      background-color hsla(0, 0%, 49%, 0.3)
    &:hover
      overflow-y auto
      padding-right 0
    .right-menu-item
      padding 4px 15px
      // border-left 1px solid var(--borderColor)
      overflow hidden
      white-space nowrap
      text-overflow ellipsis
      position relative
      &.level2
        font-size 0.8rem
      &.level3
        padding-left 27px
      &.level4
        padding-left 37px
      &.level5
        padding-left 47px
      &.level6
        padding-left 57px
      &.active
        &:before
          content ''
          position absolute
          top 5px
          left 0
          width 3px
          height 14px
          background $accentColor
          border-radius 0 4px 4px 0
        a
          color $accentColor
          opacity 1
      a
        color var(--textColor)
        opacity 0.75
        display inline-block
        width 100%
        overflow hidden
        white-space nowrap
        text-overflow ellipsis
        &:hover
          opacity 1
    &:hover
      color $accentColor
.have-body-img
  .right-menu-wrapper
    .right-menu-margin
      // padding 0.3rem 0
      // background var(--sidebarBg)
      // border-radius 5px
      .right-menu-item
        // border-color transparent
        // &.active
        // border-left 0.2rem solid $accentColor
        // &:hover
        // border-left 0.2rem solid $accentColor
</style>
