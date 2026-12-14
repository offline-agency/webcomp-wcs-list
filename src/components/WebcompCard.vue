<!--
SPDX-FileCopyrightText: NOI Techpark <digital@noi.bz.it>

SPDX-License-Identifier: AGPL-3.0-or-later
-->

<template>
  <div
    class="wcs-card"
    :class="{ 'wcs-card--no-shadow': cardShadowVisible === 'false' }"
    :style="{
      backgroundColor: cardBgColor,
      borderColor: cardBorderColor,
    }"
  >
    <!-- Thumbnail -->
    <div
      v-show="cardThumbVisible !== 'false'"
      class="wcs-card-thumb"
      :class="{ 'wcs-card-thumb--placeholder': imgFailed }"
      :style="{ backgroundColor: cardThumbBgColor, borderColor: cardBorderColor }"
    >
      <img
        v-if="!imgFailed"
        :src="imgSrc"
        alt="web component thumbnail"
        @error="onImgError"
      />
      <span
        v-if="firstTag"
        v-show="cardBadgeVisible !== 'false'"
        class="wcs-card-badge"
        :style="{
          backgroundColor: cardBadgeBgColor,
          color: cardBadgeTextColor,
          borderColor: cardBadgeBorderColor,
        }"
      >{{ firstTag }}</span>
      <span
        v-show="cardBookmarkVisible !== 'false'"
        class="wcs-card-bookmark"
        :style="{ color: cardBookmarkColor }"
        :data-card-id="cardId"
        role="button"
        tabindex="0"
        aria-label="Bookmark"
        @click="onBookmarkClick"
      >
        <IconBookmark />
      </span>
    </div>

    <!-- Body -->
    <div class="wcs-card-body">
      <p
        v-show="cardUpdatedVisible !== 'false'"
        class="wcs-card-updated"
        :style="{ color: cardUpdatedColor }"
      >{{ cardUpdatedLabel }} {{ updatedLabel }}</p>
      <h3
        v-show="cardTitleVisible !== 'false'"
        class="wcs-card-title"
        :style="{ color: cardTitleColor }"
      >#{{ webcompData.title }}</h3>
      <p
        v-show="cardRatingVisible !== 'false'"
        class="wcs-card-rating"
        :style="{ color: cardRatingColor }"
      >
        <span class="wcs-card-meta-icon" :style="{ color: cardRatingStarColor }"><IconStar /></span>
        {{ ratingDisplay }} ({{ webcompData.reviewCount ?? 0 }} reviews)
      </p>
      <p
        v-show="cardUsersVisible !== 'false'"
        class="wcs-card-users"
        :style="{ color: cardUsersColor }"
      >
        <span class="wcs-card-meta-icon"><IconUsers /></span>
        {{ userCountDisplay }} {{ cardUsersLabel }}
      </p>
      <p
        v-show="cardDescriptionVisible !== 'false'"
        class="wcs-card-desc"
        :style="{ color: cardDescriptionColor }"
      >{{ webcompData.descriptionAbstract }}</p>
      <div v-if="cardButtonVisible !== 'false'" class="wcs-card-cta">
        <a
          :href="storeUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="wcs-open-link"
          :style="{
            color: cardButtonTextColor,
            borderColor: cardButtonBorderColor,
            backgroundColor: cardButtonBgColor,
          }"
        >
          {{ cardButtonText }}
          <span
            v-show="cardButtonIconVisible !== 'false'"
            class="wcs-open-link-icon"
            :style="{ color: cardButtonIconColor }"
          >
            <IconArrowRight />
          </span>
        </a>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import { WebcompData } from '../ts/types';
import { apiBase, frontendBase } from '../ts/api';
import IconArrowRight from './IconArrowRight.vue';
import IconBookmark from './IconBookmark.vue';
import IconStar from './IconStar.vue';
import IconUsers from './IconUsers.vue';

const {
  webcompData,
  cardBgColor = '#ffffff',
  cardBorderColor = '#000000',
  cardShadowVisible = 'false',
  cardThumbBgColor = '#ffffff',
  cardThumbVisible = 'true',
  cardBadgeBgColor = '#ffffff',
  cardBadgeTextColor = '#000000',
  cardBadgeBorderColor = '#000000',
  cardBadgeVisible = 'true',
  cardBookmarkVisible = 'true',
  cardBookmarkColor = '#000000',
  cardTitleColor = '#000000',
  cardTitleVisible = 'true',
  cardUpdatedVisible = 'false',
  cardUpdatedColor = '#555555',
  cardUpdatedLabel = 'Updated',
  cardRatingVisible = 'true',
  cardRatingColor = '#000000',
  cardRatingStarColor = '#000000',
  cardUsersVisible = 'true',
  cardUsersColor = '#000000',
  cardUsersLabel = 'users',
  cardDescriptionColor = '#333333',
  cardDescriptionVisible = 'true',
  cardButtonVisible = 'true',
  cardButtonText = 'Open in store',
  cardButtonTextColor = '#000000',
  cardButtonBorderColor = 'transparent',
  cardButtonBgColor = 'transparent',
  cardButtonIconVisible = 'true',
  cardButtonIconColor = '#000000',
} = defineProps<{
  webcompData: WebcompData;
  cardBgColor?: string;
  cardBorderColor?: string;
  cardShadowVisible?: string;
  cardThumbBgColor?: string;
  cardThumbVisible?: string;
  cardBadgeBgColor?: string;
  cardBadgeTextColor?: string;
  cardBadgeBorderColor?: string;
  cardBadgeVisible?: string;
  cardBookmarkVisible?: string;
  cardBookmarkColor?: string;
  cardTitleColor?: string;
  cardTitleVisible?: string;
  cardUpdatedVisible?: string;
  cardUpdatedColor?: string;
  cardUpdatedLabel?: string;
  cardRatingVisible?: string;
  cardRatingColor?: string;
  cardRatingStarColor?: string;
  cardUsersVisible?: string;
  cardUsersColor?: string;
  cardUsersLabel?: string;
  cardDescriptionColor?: string;
  cardDescriptionVisible?: string;
  cardButtonVisible?: string;
  cardButtonText?: string;
  cardButtonTextColor?: string;
  cardButtonBorderColor?: string;
  cardButtonBgColor?: string;
  cardButtonIconVisible?: string;
  cardButtonIconColor?: string;
}>();

// Always use the API thumb URL as primary; on error the thumbnail falls back
// to the grey gradient placeholder (see .wcs-card-thumb--placeholder).
const imgSrc = `${apiBase}/webcomponent/${webcompData.uuid}/logo/thumb`;
const imgFailed = ref(false);
function onImgError() {
  imgFailed.value = true;
}

function onBookmarkClick() {
  console.log('Bookmark clicked', {
    cardId,
  });
}

const cardId = webcompData.uuid;

const firstTag = computed(() => webcompData.searchTags[0] ?? '');

const updatedLabel = computed(() => webcompData.updatedAt ?? 'unknown');

const ratingDisplay = computed(() =>
  webcompData.rating !== undefined ? webcompData.rating.toFixed(1) : '0.0'
);

// Dot as thousands separator, as in the design: 2150 -> "2.150"
const userCountDisplay = computed(() =>
  (webcompData.userCount ?? 0).toLocaleString('de-DE')
);

const storeUrl = computed(() =>
  `${frontendBase}/webcomponent/${webcompData.shortName}`
);
</script>
