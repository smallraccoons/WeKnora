<template>
  <SettingDrawer
    v-model:visible="drawerVisible"
    :title="$t('knowledgeBase.metadataTitle')"
    :description="$t('knowledgeBase.metadataDescription')"
    icon="info-circle"
    width="640px"
    :min-width="480"
    :max-width="900"
    resizable
    storage-key="setting-drawer:width:kb-metadata"
    :hide-footer="true"
  >
    <section class="setting-drawer__section">
      <t-tabs v-model="activeTab" class="metadata-tabs">
        <t-tab-panel value="overview" :label="$t('knowledgeBase.metadataTabOverview')">
          <div class="metadata-field-grid">
            <div v-for="field in overviewFields" :key="field.key" class="metadata-field">
              <span class="metadata-field-label">{{ field.label }}</span>
              <span v-if="field.key !== 'completeness'" class="metadata-field-value">{{ field.value }}</span>
              <span v-else class="metadata-field-value">
                <t-progress
                  :percentage="metadata.completeness"
                  :label="`${metadata.completeness}%`"
                  size="small"
                  style="width: 100%"
                />
              </span>
            </div>
          </div>
        </t-tab-panel>
        <t-tab-panel value="classification" :label="$t('knowledgeBase.metadataTabClassification')">
          <div class="metadata-field-grid">
            <div v-for="field in classificationFields" :key="field.key" class="metadata-field">
              <span class="metadata-field-label">{{ field.label }}</span>
              <span v-if="field.key !== 'keywords'" class="metadata-field-value">{{ field.value }}</span>
              <span v-else class="metadata-field-value">
                <t-tag
                  v-for="kw in metadata.keywords"
                  :key="kw"
                  size="small"
                  theme="primary"
                  variant="light"
                  class="keyword-tag"
                >
                  {{ kw }}
                </t-tag>
              </span>
            </div>
          </div>
        </t-tab-panel>
        <t-tab-panel value="governance" :label="$t('knowledgeBase.metadataTabGovernance')">
          <div class="metadata-field-grid">
            <div v-for="field in governanceFields" :key="field.key" class="metadata-field">
              <span class="metadata-field-label">{{ field.label }}</span>
              <span v-if="field.key !== 'summary'" class="metadata-field-value">{{ field.value }}</span>
              <span v-else class="metadata-field-value metadata-field-summary">{{ metadata.summary }}</span>
            </div>
          </div>
        </t-tab-panel>
        <t-tab-panel value="technical" :label="$t('knowledgeBase.metadataTabTechnical')">
          <div class="metadata-field-grid">
            <div v-for="field in technicalFields" :key="field.key" class="metadata-field">
              <span class="metadata-field-label">{{ field.label }}</span>
              <span class="metadata-field-value">{{ field.value }}</span>
            </div>
          </div>
        </t-tab-panel>
      </t-tabs>
    </section>
  </SettingDrawer>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { useI18n } from 'vue-i18n'
import SettingDrawer from '@/components/settings/SettingDrawer.vue'
import { formatFileSize } from '@/utils/files'

interface KnowledgeItem {
  id: string
  file_name?: string
  original_file_name?: string
  type?: string
  file_type?: string
  file_size?: number | string
  parse_status?: string
  updated_at?: string
}

const props = defineProps<{
  visible: boolean
  knowledgeItem: KnowledgeItem | null
}>()

const emit = defineEmits<{
  'update:visible': [boolean]
}>()

const { t } = useI18n()

const drawerVisible = computed({
  get: () => props.visible,
  set: (value: boolean) => emit('update:visible', value),
})

const activeTab = ref('overview')

const mockMetadata = {
  fileEncoding: 'UTF-8',
  businessCategory1: '养护技术与设施资产管理',
  businessCategory2: '桥梁养护',
  responsibleOrg: '高速运管中心',
  responsibleDept: '技术管理部',
  fileStatus: '已发布',
  completeness: 85,
  fileNature: '内部制度',
  fileDocType: '管理办法',
  businessScenario: '桥梁巡查、预防性养护',
  applicableTarget: '桥梁、养护工程',
  riskLabel: '安全生产、工程质量',
  keywords: ['桥梁', '养护', '巡查', '安全生产', '工程质量', '管理'],
  responsiblePerson: '技术管理部',
  accessPermission: '内部公开',
  effectiveDate: '2024-06-01',
  expirationDate: '2030-12-31',
  version: 'V1.0',
  source: '集团内部',
  summary: '用于展示文件元数据页面交互和字段布局的模拟说明。',
  embedStatus: '已完成',
}

const metadata = computed(() => ({
  ...mockMetadata,
  fileName: props.knowledgeItem?.file_name || '-',
  knowledgeId: props.knowledgeItem?.id || '-',
  originalFileName: props.knowledgeItem?.original_file_name || props.knowledgeItem?.file_name || '-',
  resourceType: props.knowledgeItem?.type === 'manual' ? t('knowledgeBase.metadataResourceTypeManual') : '文档',
  fileSize: props.knowledgeItem?.file_size ? formatFileSize(Number(props.knowledgeItem.file_size)) : '-',
  parseStatus: props.knowledgeItem?.parse_status === 'completed' ? t('knowledgeBase.metadataStatusCompleted')
    : props.knowledgeItem?.parse_status === 'processing' ? t('knowledgeBase.metadataStatusProcessing')
    : props.knowledgeItem?.parse_status === 'pending' ? t('knowledgeBase.metadataStatusPending')
    : props.knowledgeItem?.parse_status === 'failed' ? t('knowledgeBase.metadataStatusFailed')
    : props.knowledgeItem?.parse_status || '-',
  uploadTime: props.knowledgeItem?.updated_at || '-',
  updateTime: props.knowledgeItem?.updated_at || '-',
}))

interface MetadataField {
  key: string
  label: string
  value: string | number
}

const overviewFields = computed<MetadataField[]>(() => [
  { key: 'fileName', label: t('knowledgeBase.metadataFieldFileName'), value: metadata.value.fileName },
  { key: 'fileEncoding', label: t('knowledgeBase.metadataFieldFileEncoding'), value: metadata.value.fileEncoding },
  { key: 'businessCategory1', label: t('knowledgeBase.metadataFieldBusinessCategory1'), value: metadata.value.businessCategory1 },
  { key: 'businessCategory2', label: t('knowledgeBase.metadataFieldBusinessCategory2'), value: metadata.value.businessCategory2 },
  { key: 'responsibleOrg', label: t('knowledgeBase.metadataFieldResponsibleOrg'), value: metadata.value.responsibleOrg },
  { key: 'responsibleDept', label: t('knowledgeBase.metadataFieldResponsibleDept'), value: metadata.value.responsibleDept },
  { key: 'fileStatus', label: t('knowledgeBase.metadataFieldFileStatus'), value: metadata.value.fileStatus },
  { key: 'completeness', label: t('knowledgeBase.metadataFieldCompleteness'), value: metadata.value.completeness },
])

const classificationFields = computed<MetadataField[]>(() => [
  { key: 'businessCategory1', label: t('knowledgeBase.metadataFieldBusinessCategory1'), value: metadata.value.businessCategory1 },
  { key: 'businessCategory2', label: t('knowledgeBase.metadataFieldBusinessCategory2'), value: metadata.value.businessCategory2 },
  { key: 'fileNature', label: t('knowledgeBase.metadataFieldFileNature'), value: metadata.value.fileNature },
  { key: 'fileDocType', label: t('knowledgeBase.metadataFieldFileDocType'), value: metadata.value.fileDocType },
  { key: 'businessScenario', label: t('knowledgeBase.metadataFieldBusinessScenario'), value: metadata.value.businessScenario },
  { key: 'applicableTarget', label: t('knowledgeBase.metadataFieldApplicableTarget'), value: metadata.value.applicableTarget },
  { key: 'riskLabel', label: t('knowledgeBase.metadataFieldRiskLabel'), value: metadata.value.riskLabel },
  { key: 'keywords', label: t('knowledgeBase.metadataFieldKeywords'), value: '' },
])

const governanceFields = computed<MetadataField[]>(() => [
  { key: 'responsiblePerson', label: t('knowledgeBase.metadataFieldResponsiblePerson'), value: metadata.value.responsiblePerson },
  { key: 'fileStatus', label: t('knowledgeBase.metadataFieldFileStatus'), value: metadata.value.fileStatus },
  { key: 'accessPermission', label: t('knowledgeBase.metadataFieldAccessPermission'), value: metadata.value.accessPermission },
  { key: 'effectiveDate', label: t('knowledgeBase.metadataFieldEffectiveDate'), value: metadata.value.effectiveDate },
  { key: 'expirationDate', label: t('knowledgeBase.metadataFieldExpirationDate'), value: metadata.value.expirationDate },
  { key: 'version', label: t('knowledgeBase.metadataFieldVersion'), value: metadata.value.version },
  { key: 'source', label: t('knowledgeBase.metadataFieldSource'), value: metadata.value.source },
  { key: 'summary', label: t('knowledgeBase.metadataFieldSummary'), value: metadata.value.summary },
])

const technicalFields = computed<MetadataField[]>(() => [
  { key: 'knowledgeId', label: t('knowledgeBase.metadataFieldKnowledgeId'), value: metadata.value.knowledgeId },
  { key: 'originalFileName', label: t('knowledgeBase.metadataFieldOriginalFileName'), value: metadata.value.originalFileName },
  { key: 'resourceType', label: t('knowledgeBase.metadataFieldResourceType'), value: metadata.value.resourceType },
  { key: 'fileSize', label: t('knowledgeBase.metadataFieldFileSize'), value: metadata.value.fileSize },
  { key: 'parseStatus', label: t('knowledgeBase.metadataFieldParseStatus'), value: metadata.value.parseStatus },
  { key: 'embedStatus', label: t('knowledgeBase.metadataFieldEmbedStatus'), value: metadata.value.embedStatus },
  { key: 'uploadTime', label: t('knowledgeBase.metadataFieldUploadTime'), value: metadata.value.uploadTime },
  { key: 'updateTime', label: t('knowledgeBase.metadataFieldUpdateTime'), value: metadata.value.updateTime },
])
</script>

<style scoped lang="less">
.metadata-tabs {
  :deep(.t-tabs__content) {
    padding-top: 16px;
  }
}

.metadata-field-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0;
  border: 1px solid var(--td-component-stroke);
  border-radius: 6px;
  overflow: hidden;
}

.metadata-field {
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding: 12px 16px;
  border-bottom: 1px solid var(--td-component-stroke);
  border-right: 1px solid var(--td-component-stroke);
  background: var(--td-bg-color-container);

  &:nth-child(2n) {
    border-right: none;
  }

  &:nth-last-child(-n+2) {
    border-bottom: none;
  }
}

.metadata-field-label {
  font-size: 12px;
  color: var(--td-text-color-placeholder);
  line-height: 1.4;
}

.metadata-field-value {
  font-size: 14px;
  color: var(--td-text-color-primary);
  line-height: 1.5;
  word-break: break-all;
}

.metadata-field-summary {
  white-space: pre-wrap;
}

.keyword-tag {
  margin-right: 6px;
  margin-bottom: 4px;
}
</style>
