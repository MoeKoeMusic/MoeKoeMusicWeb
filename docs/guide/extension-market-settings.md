# 插件市场设置帮助

## 插件市场换源 {#change-registry}
插件市场默认从 GitHub 拉取插件数据，这在某些情况下可能导致插件市场因为 `Failed to fetch` 加载失败（[#1254](https://github.com/MoeKoeMusic/MoeKoeMusic/issues/1254)）。  
要对插件市场进行换源操作，你需要修改基础地址和索引文件。  

::: warning 警告
我们不对任何第三方源提供的内容负责！请确保你要切换的源值得信任！  
:::

::: tip 小提示
“基础地址”是可以直接填入**完整地址**的，但要确保“索引文件”为**空**。  
:::

### Base URL
请求的基础地址，与索引文件配合。  
示例：`https://example.com/`  
默认值：`https://raw.githubusercontent.com/`  

### 索引文件 {#index-file}
请求的索引文件，与基础地址配合。  

::: details 兼容的索引文件格式
```ts
{
  id: string,
  name: string,
  description: string,
  tags?: string[] | null,
  iconUrl?: string | null,
  version: string,
  minversion?: string | null,
  status?: 'active' | 'delisted' | null,
  author: string,
  repositoryUrl?: string | null,
  downloadUrl: string,
  buildRequired: boolean,
  networkAccess: boolean,
  fileAccess: boolean,
  binaryContent: boolean,
  storageAccess: boolean,
  approvedAt?: string | null,
  approvedIssueNumber?: number | null,
  approvedIssueUrl?: string | null,
  snapshot?: {
    type: 'repository-tree' | 'release-asset',
    pluginId?: string | null,
    pluginName?: string | null,
    pluginDescription?: string | null,
    iconPath?: string | null,
    iconUrl?: string | null,
    version?: string | null,
    minversion?: string | null,
    repository?: string | null,
    repositoryUrl?: string | null,
    reviewRef?: string | null,
    snapshotUrl?: string | null,
    downloadUrl?: string | null,
    release?: null | {
      tag: string,
      name: string,
      publishedAt: string,
      assetName: string,
      assetSize: number,
      downloadUrl?: string | null
    }
  },
  snapshotUrl?: string | null
}[]
```
:::

示例：`plugins.json`  
默认值：`MoeKoeMusic/MoeKoeMusic-Plugins/refs/heads/main/plugins.json`  
