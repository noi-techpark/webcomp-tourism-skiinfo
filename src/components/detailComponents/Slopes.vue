<!--
SPDX-FileCopyrightText: NOI Techpark <digital@noi.bz.it>

SPDX-License-Identifier: AGPL-3.0-or-later
-->

<template>
  <div>
    <!-- no difficulty available for any slope: plain list, same grid as the lifts -->
    <div v-if="slopesWithoutColor" class="row gy-3">
      <div
        v-for="slope in slopesWithoutColor"
        :key="slope.Id"
        class="col-12 col-md-6 col-lg-4"
      >
        <OpenClosed :is-open="slope.IsOpen">
          <template #title>
            <span class="fs-5 fw-bold">
              {{ getDetail(slope).Title }}
            </span>
          </template>
          <template>
            <span>{{ getinfo(slope).join(' | ') }}</span>
          </template>
        </OpenClosed>
      </div>
    </div>
    <div v-else-if="slopeColors" class="row gy-3">
      <div
        v-for="{ color, slopes } in slopeColors"
        :key="color"
        class="col-12 col-md-6 col-lg-4"
      >
        <div>
          <div
            class="skiinfo-section-head mx-2 mt-2 p-2 d-flex align-items-baseline gap-2"
          >
            <h2 class="fs-3 mb-0 fw-bold" :class="`text-slope-${color}`">
              {{ slopes.length }}
              {{ $t(color) }}
            </h2>
            <small class="text-secondary">{{
              getColorInfo(color).join(' | ')
            }}</small>
          </div>

          <div class="mx-2 mb-2 d-flex flex-column gap-3 px-2 py-4">
            <OpenClosed
              v-for="slope in slopes"
              :key="slope.Id"
              :is-open="slope.IsOpen"
            >
              <template #title>
                <span class="fs-5 fw-bold mb-0">
                  {{ getDetail(slope).Title }}
                </span>
              </template>
              <template>
                <span>{{ getinfo(slope).join(' | ') }}</span>
              </template>
            </OpenClosed>
          </div>
        </div>
      </div>
    </div>
    <div v-else class="text-center">
      <span>{{ $t('noData.slopes') }}</span>
    </div>
  </div>
</template>

<script lang="ts">
import { ODHActivityPoiLinked, SkiAreaLinked } from '@/api/models';
import Vue, { PropType } from 'vue';
import OpenClosed from './OpenClosed.vue';
import { loadSkiAreaPois } from './skiAreaPois';

type Color = 'blue' | 'red' | 'black' | 'other';

export default Vue.extend({
  components: {
    OpenClosed,
  },
  props: {
    item: {
      type: Object as PropType<SkiAreaLinked>,
      required: true,
    },
    language: {
      type: String,
      required: false,
      default: 'en',
    },
  },
  data() {
    const data: {
      slopes: ODHActivityPoiLinked[] | null;
    } = {
      slopes: null,
    };

    return data;
  },
  computed: {
    slopeColors(): { color: Color; slopes: ODHActivityPoiLinked[] }[] | null {
      const colorMap: Record<string, Color> = {
        '2': 'blue',
        '4': 'red',
        '6': 'black',
        other: 'other',
      };

      if (!this.slopes) return null;

      return this.slopes
        .reduce<{ color: string; slopes: ODHActivityPoiLinked[] }[]>(
          (acc, slope) => {
            // no difficulty available (e.g. source lts) -> other
            const colorCode = slope.Ratings?.Difficulty ?? 'other';

            const colorEntry = acc.find((e) => e.color === colorCode);

            //console.log(colorCode);

            if (colorEntry) {
              colorEntry.slopes.push(slope);
            } else {
              acc.push({
                color: colorCode,
                slopes: [slope],
              });
            }

            return acc;
          },
          []
        )
        .sort(({ color: a }, { color: b }) => (a > b ? 1 : a < b ? -1 : 0))
        .map(({ color, slopes }) => {
          return {
            color: colorMap[color],
            slopes,
          };
        })
        .map((color) => {
          color.slopes.sort(({ IsOpen: a }, { IsOpen: b }) =>
            !a && b ? 1 : a && !b ? -1 : 0
          );
          return color;
        });
    },
    slopesWithoutColor(): ODHActivityPoiLinked[] | null {
      const groups = this.slopeColors;
      return groups?.length === 1 && groups[0].color === 'other'
        ? groups[0].slopes
        : null;
    },
  },
  created() {
    this.init();
  },
  watch: {
    item: function() {
      this.init();
    },
  },
  methods: {
    init() {
      this.loadSlopes();
    },
    getDetail(slope: ODHActivityPoiLinked) {
      return slope.Detail?.[this.language] ?? {};
    },
    getinfo(slope: ODHActivityPoiLinked): string[] {
      return [
        slope.DistanceLength ? slope.DistanceLength + ' m' : '',
        slope.AltitudeDifference ? slope.AltitudeDifference + ' hm' : '',
      ].filter((e) => e !== '');
    },
    getColorInfo(color: Color): string[] {
      const slopeKm =
        color === 'blue'
          ? this.item.SlopeKmBlue
          : color === 'red'
          ? this.item.SlopeKmRed
          : color === 'black'
          ? this.item.SlopeKmBlack
          : '';

      const openSlopes = this.slopeColors
        ?.find(({ color: entryColor }) => entryColor === color)
        ?.slopes.filter((slope) => slope.IsOpen)
        .length.toString();

      return [
        slopeKm ? slopeKm + ' km' : '',
        openSlopes ? openSlopes + ' ' + this.$t('open') : '',
      ].filter((e) => e != '');
    },
    loadSlopes() {
      if (!this.item.Id) return;
      loadSkiAreaPois(this.item, 'slopes', this.language).then((slopes) => {
        this.slopes = slopes.length === 0 ? null : slopes;
      });
    },
  },
});
</script>
