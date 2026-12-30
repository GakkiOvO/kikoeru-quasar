<template>
  <q-img
    class="cover-sfw"
    :src="coverUrl"
    :ratio="4/3"
    :img-class="imgClass"
    style="max-width: 560px;"
    transition="fade"
    @mouseover="toggleBlurFlag()"
    @mouseout="toggleBlurFlag()"
  >
    <div class="absolute-top-left transparent" style="padding: 0;">
      <q-chip dense square color="brown" text-color="white" class="q-ma-sm shadow-3">
        {{`${rjcode}`}}
      </q-chip>
    </div>

    <div v-if="release !== ''" class="absolute-bottom-right transparent" style="padding: 0px;">
      <q-chip dense square color="blue-grey" text-color="white" class="q-ma-sm shadow-3">
        {{release}}
      </q-chip>
    </div>

    <div class="absolute-top-right transparent cover-top-right" style="padding: 0px;">
      <!-- 打开作品所在文件夹：叠在右上角原位，悬停时替换歌词标签显示 -->
      <q-btn
        v-if="showFolderButton"
        dense
        round
        flat
        class="open-folder-btn shadow-3"
        :loading="folderOpening"
        @click.stop.prevent="openWorkFolder"
      >
        <span class="open-folder-emoji">📂</span>
      </q-btn>

      <div v-if="lyricList.length > 0" class="column items-end lyric-chips">
        <q-chip v-for="lyric in lyricList" :key="lyric" dense square color="green-7" text-color="white" class="q-ma-sm shadow-3">
          {{ {ai: "AI歌词", local: "本地歌词"}[lyric] }}
        </q-chip>
      </div>
    </div>

    <!-- 标签 -->
    <div class="q-pa-none q-ma-sm absolute-bottom-left tags-panel">
      <router-link
        v-for="tag in tags"
        :key='tag.id'
        :to="`/works?tagId=${tag.id}`"
        >
        <q-chip dense square class="shadow-3">
          {{ tag.name }}
        </q-chip>
      </router-link>
    </div>

    <!--其他自定义组件-->
    <slot name="cover"></slot>
  </q-img>
</template>

<script>

import { idNumberToCode } from 'src/utils'
import NotifyMixin from '../mixins/Notification.js'

export default {
  name: 'CoverSFW',

  mixins: [NotifyMixin],

  props: {
    workid: {
      type: Number,
      required: true
    },
    
    nsfw: {
      type: Boolean,
      default: true
    },

    release: {
      required: true
    },

    lyric_status: { // "", "ai", "local", "ai_local"
      type: String,
      require: true,
    },

    tags: {
      type: Array,
      require: false,
      default() {return [];}
    },

    // 是否在封面右上角显示「打开所在文件夹」按钮（远程媒体库不支持）
    showFolderButton: {
      type: Boolean,
      default: false
    },
  },

  data () {
    return {
      blurFlag: true,
      folderOpening: false,
    }
  },

  computed: {
    coverUrl () {
      // 从 LocalStorage 中读取 token
      const token = this.$q.localStorage.getItem('jwt-token') || ''
      return this.workid ? `/api/cover/${this.workid}?token=${token}` : ""
    },

    rjcode () {
      return idNumberToCode(this.workid)
    },

    imgClass () {
      if (this.$q.platform.is.mobile) {
        // 在移动设备上图片直接显示
        return ""
      } else {
        if (!this.nsfw) {
          // 在PC上SFW的图片直接显示
          return ""
        } else {
          // 在PC上NSFW的图片鼠标悬停显示
          return this.blurFlag ? "blur-image" : ""
        }
      }
    },

    lyricList() {
      return this.lyric_status 
      ? this.lyric_status.split("_")
      : [];
    }
  },

  methods: {
    toggleBlurFlag () {
      this.blurFlag = !this.blurFlag
    },

    openWorkFolder () {
      if (this.folderOpening) return
      this.folderOpening = true
      this.$axios.post(`/api/files/${this.workid}/open-folder`)
        .catch((error) => {
          const msg = (error.response && error.response.data && error.response.data.error)
            || error.message
            || '打开文件夹失败'
          this.showErrNotif(msg)
        })
        .finally(() => {
          this.folderOpening = false
        })
    }
  }
}
</script>

<style scoped lang="scss">
.blur-image {
  filter: blur(10px);
}

.cover-top-right {
  position: absolute;
}

.lyric-chips {
  transition: opacity 0.2s;
}

.open-folder-btn {
  position: absolute;
  top: 4px;
  right: 4px;
  z-index: 2;
  margin: 0;
  width: 36px;
  height: 36px;
  min-height: 36px;
  background: rgba(0, 0, 0, 0.45);
  color: white;
  border-radius: 50%;
  opacity: 0;
  transition: opacity 0.2s;
}

/* 平时隐藏，鼠标移到右上角图标位置时：图标显示、歌词标签让位隐藏 */
.open-folder-btn:hover,
.open-folder-btn:focus {
  opacity: 1;
}

.open-folder-btn:hover ~ .lyric-chips,
.open-folder-btn:focus ~ .lyric-chips {
  opacity: 0;
}

.open-folder-emoji {
  font-size: 18px;
  line-height: 1;
}

.tags-panel {
  opacity: calc(var(--hover-work-card) + var(--active-work-card) + var(--sim-hover-work-card));
  transition: opacity 0.2s;
  padding: 0;
  max-width: 70%;
  background: rgba(0,0,0,0.5);
  border-radius: 5px;
  // background: radial-gradient(closest-side at center, rgba(0, 0, 0, 0.8) 0, rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0) 100%);
  // background: linear-gradient(to right, rgba(0, 0, 0, 0), rgba(0,0,0,0.4) 30%, rgba(0,0,0,0.5) 50%, rgba(0,0,0,0.4) 70%, rgba(0,0,0,0));
}

</style>