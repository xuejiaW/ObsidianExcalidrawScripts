/*
This script shows a UI to select stroke style with properly styled previews.

```javascript
*/

if(!ea.verifyMinimumPluginVersion || !ea.verifyMinimumPluginVersion("1.5.21")) {
  new Notice("This script requires a newer version of Excalidraw. Please install the latest version.");
  return;
}

// 获取当前选中的元素
const elements = ea.getViewSelectedElements();

if (!elements || elements.length === 0) {
  new Notice("请先选中至少一条线条或箭头");
  return;
}

// 只处理线条与箭头
const editableElements = elements.filter(el => 
  el && (el.type === "line" || el.type === "arrow")
);

if (editableElements.length === 0) {
  new Notice("所选元素中没有线条/箭头");
  return;
}

function isDarkTheme() {
  return document.body.hasClass('theme-dark') || 
         getComputedStyle(document.body).getPropertyValue('--background-primary').includes('dark') ||
         window.matchMedia('(prefers-color-scheme: dark)').matches;
}

async function createRealExcalidrawPreview(strokeStyle) {
  try {
    const previewEA = new window.ExcalidrawAutomate.constructor(ea.plugin);
    
    previewEA.reset();
    const isDark = isDarkTheme();
    previewEA.style.strokeColor = isDark ? "#ffffff" : "#000000";
    previewEA.style.strokeWidth = 3;
    previewEA.style.strokeStyle = strokeStyle;
    previewEA.style.roughness = 0;
    previewEA.canvas.theme = isDark ? "dark" : "light";
    previewEA.canvas.viewBackgroundColor = "transparent";
    
    previewEA.addLine([[6, 12], [58, 12]]);
    
    const svg = await previewEA.createSVG(
      undefined,
      false,
      { 
        ...previewEA.getExportSettings(false, false),
        withBackground: false
      },
      previewEA.getEmbeddedFilesLoader(),
      previewEA.canvas.theme,
      2
    );
    
    previewEA.reset();
    
    if (svg) {
      svg.setAttribute('width', '64');
      svg.setAttribute('height', '24');
      svg.style.display = 'block';
      svg.style.background = 'transparent';
      return svg;
    }
    
    return null;
    
  } catch (error) {
    return null;
  }
}

// 创建样式选择界面
async function createStyleSelector() {
  const isDark = isDarkTheme();
  
  // 创建遮罩层
  const overlay = document.createElement('div');
  overlay.style.cssText = `
    position: fixed;
    top: 0;
    left: 0;
    width: 100vw;
    height: 100vh;
    background: rgba(0, 0, 0, 0.5);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 10000;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  `;
  overlay.tabIndex = -1;

  // 创建主容器
  const container = document.createElement('div');
  container.style.cssText = `
    background: var(--background-primary, ${isDark ? '#2d2d2d' : 'white'});
    border: 1px solid var(--border-color, ${isDark ? '#444' : '#ddd'});
    border-radius: 8px;
    padding: 24px;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.3);
    min-width: 380px;
    text-align: center;
    outline: none;
  `;
  container.tabIndex = -1;

  // 标题
  const title = document.createElement('h3');
  title.textContent = '选择线条样式';
  title.style.cssText = `
    margin: 0 0 20px 0;
    color: var(--text-normal, ${isDark ? '#ffffff' : '#333333'});
    font-size: 18px;
  `;

  // 加载提示
  const loadingDiv = document.createElement('div');
  loadingDiv.textContent = '正在生成预览...';
  loadingDiv.style.cssText = `
    color: var(--text-muted, ${isDark ? '#cccccc' : '#666666'});
    font-size: 14px;
    margin: 20px 0;
  `;

  // 先显示加载界面
  container.appendChild(title);
  container.appendChild(loadingDiv);
  overlay.appendChild(container);
  document.body.appendChild(overlay);

  // 按钮容器
  const buttonContainer = document.createElement('div');
  buttonContainer.style.cssText = `
    display: flex;
    gap: 16px;
    justify-content: center;
    margin-bottom: 16px;
  `;

  // 创建样式按钮
  const styles = [
    { name: 'solid', label: '实线', key: '1' },
    { name: 'dashed', label: '虚线', key: '2' },
    { name: 'dotted', label: '点线', key: '3' }
  ];

  // 异步生成每个按钮的预览
  const buttons = await Promise.all(styles.map(async (style, index) => {
    const button = document.createElement('button');
    button.style.cssText = `
      padding: 12px 16px;
      border: 2px solid var(--interactive-accent, #007acc);
      background: var(--background-secondary, ${isDark ? '#404040' : '#f5f5f5'});
      color: var(--text-normal, ${isDark ? '#ffffff' : '#333333'});
      border-radius: 6px;
      cursor: pointer;
      font-size: 14px;
      min-width: 90px;
      min-height: 56px;
      transition: all 0.2s;
      position: relative;
      outline: none;
      display: flex;
      align-items: center;
      justify-content: center;
    `;
    
    // 创建预览容器
    const previewContainer = document.createElement('div');
    previewContainer.style.cssText = `
      width: 64px;
      height: 24px;
      display: flex;
      align-items: center;
      justify-content: center;
      background: transparent;
    `;
    
    // 生成预览
    const preview = await createRealExcalidrawPreview(style.name);
    if (preview) {
      previewContainer.appendChild(preview);
    } else {
      // 如果预览生成失败，显示文本标签作为备选
      previewContainer.innerHTML = `<span style="font-size: 10px; color: var(--text-muted);">${style.label}</span>`;
    }
    
    button.appendChild(previewContainer);
    
    // 鼠标悬停效果
    button.onmouseenter = () => {
      button.style.background = 'var(--interactive-accent, #007acc)';
      button.style.color = 'white';
      button.style.transform = 'translateY(-2px)';
      button.style.boxShadow = '0 4px 12px rgba(0, 123, 204, 0.3)';
    };
    
    button.onmouseleave = () => {
      button.style.background = `var(--background-secondary, ${isDark ? '#404040' : '#f5f5f5'})`;
      button.style.color = `var(--text-normal, ${isDark ? '#ffffff' : '#333333'})`;
      button.style.transform = 'translateY(0)';
      button.style.boxShadow = 'none';
    };
    
    // 点击事件
    button.onclick = () => applyStyle(style.name);
    
    return button;
  }));

  // 移除加载提示，显示按钮
  container.removeChild(loadingDiv);
  buttons.forEach(button => buttonContainer.appendChild(button));

  // 提示文字
  const hint = document.createElement('div');
  hint.textContent = '使用键盘 1、2、3 或点击按钮选择样式';
  hint.style.cssText = `
    font-size: 12px;
    color: var(--text-muted, ${isDark ? '#cccccc' : '#666666'});
    margin-bottom: 16px;
  `;

  // 取消按钮
  const cancelButton = document.createElement('button');
  cancelButton.textContent = '取消 (ESC)';
  cancelButton.style.cssText = `
    padding: 8px 16px;
    border: 1px solid var(--interactive-normal, ${isDark ? '#555' : '#ccc'});
    background: var(--background-secondary, ${isDark ? '#404040' : '#f5f5f5'});
    color: var(--text-normal, ${isDark ? '#ffffff' : '#333333'});
    border-radius: 4px;
    cursor: pointer;
    font-size: 12px;
    outline: none;
    transition: all 0.2s;
  `;
  
  cancelButton.onmouseenter = () => {
    cancelButton.style.background = `var(--background-modifier-hover, ${isDark ? '#505050' : '#e5e5e5'})`;
  };
  
  cancelButton.onmouseleave = () => {
    cancelButton.style.background = `var(--background-secondary, ${isDark ? '#404040' : '#f5f5f5'})`;
  };
  
  cancelButton.onclick = closeDialog;

  // 组装界面
  container.appendChild(buttonContainer);
  container.appendChild(hint);
  container.appendChild(cancelButton);

  // 应用样式的函数
  function applyStyle(strokeStyle) {
    ea.copyViewElementsToEAforEditing(editableElements);
    
    const elementsInEA = ea.getElements();
    elementsInEA.forEach(el => {
      if (el && (el.type === "line" || el.type === "arrow")) {
        el.strokeStyle = strokeStyle;
      }
    });
    
    ea.addElementsToView(false, false);
    new Notice(`已将 ${editableElements.length} 个元素设置为 ${strokeStyle} 样式`);
    closeDialog();
  }

  // 关闭对话框
  function closeDialog() {
    if (overlay.parentNode) {
      document.body.removeChild(overlay);
    }
    document.removeEventListener('keydown', keyHandler, true);
  }

  // 键盘事件处理器
  function keyHandler(e) {
    e.preventDefault();
    e.stopPropagation();
    
    if (e.type === 'keydown') {
      if (e.key === '1') {
        applyStyle('solid');
      } else if (e.key === '2') {
        applyStyle('dashed');
      } else if (e.key === '3') {
        applyStyle('dotted');
      } else if (e.key === 'Escape') {
        closeDialog();
      }
    }
  }

  // 点击遮罩层关闭
  overlay.onclick = (e) => {
    if (e.target === overlay) {
      closeDialog();
    }
  };

  // 设置焦点和事件监听
  setTimeout(() => {
    overlay.focus();
  }, 10);
  
  document.addEventListener('keydown', keyHandler, true);
}

// 显示样式选择器
createStyleSelector();