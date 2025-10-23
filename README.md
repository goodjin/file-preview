# Document Preview Service

A document preview service that converts various document formats to PDF for preview in the browser using LibreOffice's UNO interface.

## 功能特点

- 支持多种文档格式（Word, Excel, PowerPoint, OpenDocument）
- 拖放上传
- 响应式设计，支持移动设备
- 实时预览
- 简洁直观的用户界面

## 系统要求

1. Python 3.7+
2. LibreOffice 已安装
3. unoserver 库（通过 `pip install unoserver` 安装）

## 安装步骤

1. 克隆仓库
2. 安装依赖：
   ```
   pip install -r requirements.txt
   ```

## 运行服务

1. 启动服务：
   ```
   python server.py
   ```
2. 打开浏览器访问：`http://localhost:8000`

## 使用说明

1. 点击上传区域或直接拖放文件到指定区域
2. 等待文档转换完成
3. 在浏览器中预览转换后的PDF文档
4. 点击"Upload New Document"可以上传新文档
