<template>
  <view class="container">
    <view class="control-panel">
      <view class="panel-title">空调控制面板</view>
      
      <view class="control-group">
        <view class="control-title">模式选择</view>
        <view class="button-row">
          <button class="control-button" :class="{ active: sendd.model === 0 }" @click="changeModel(0)" :disabled="sendd.mode===0">制冷</button>
          <button class="control-button" :class="{ active: sendd.model === 1 }" @click="changeModel(1)" :disabled="sendd.mode===0">制热</button>
        </view>
      </view>
      
      <view class="control-group">
        <view class="control-title">风速调节</view>
        <view class="button-row wind-row">
          <button class="control-button" :class="{ active: sendd.wind === index }" @click="changeWind(index)" :disabled="sendd.mode===0" v-for="(item, index) in 4" :key="index">{{ index + 1 }}</button>
        </view>
      </view>
      
      <view class="control-group">
        <view class="control-title">运行模式</view>
        <view class="button-row">
          <button class="control-button" :class="{ active: sendd.mode === 0 }" @click="changeMode(0)">自动</button>
          <button class="control-button" :class="{ active: sendd.mode === 1 }" @click="changeMode(1)">手动</button>
        </view>
      </view>
      
      <view class="current-settings">
        <text>当前设置：{{ getModeText() }} | 风速：{{ sendd.wind + 1 }} | 模式：{{ sendd.mode === 0 ? '自动' : '手动' }}</text>
      </view>
    </view>

    <!-- 实时数据展示区域 -->
    <view class="data-panel">
      <view class="panel-title">实时数据</view>
      <view class="data-item">
        <text class="data-label">当前温度：</text>
        <text class="data-value">{{ temperature || '--' }}℃</text>
      </view>
      <view class="data-item">
        <text class="data-label">当前湿度：</text>
        <text class="data-value">{{ humidity || '--' }}%</text>
      </view>
    </view>
    
    <view class="connection-status">
      <text :class="{ connected: connected, disconnected: !connected }">连接状态：{{ connected ? '已连接' : '未连接' }}</text>
    </view>
    
    <view class="connection-panel">
      <view class="panel-title">连接设置</view>
      <view class="input-group">
        <input v-model="serverUrl" placeholder="wss://oaf17d76.ala.cn-hangzhou.emqxsl.cn:8084/mqtt" />
        <input v-model="topic" placeholder="test/topic" />
        <input v-model="message" placeholder="输入消息内容" />
      </view>
      <view class="button-group">
        <button @click="connect" class="action-button connect-btn">连接</button>
        <button @click="disconnect" :disabled="!connected" class="action-button disconnect-btn">断开</button>
        <button @click="sendMessage" :disabled="!connected" class="action-button send-btn">发送</button>
      </view>
    </view>
    
    <view class="logs-panel">
      <view class="panel-title">系统日志</view>
      <view class="logs-container">
        <text v-for="(log, index) in logs" :key="index" class="log-item">{{ log }}</text>
      </view>
    </view>
  </view>
</template>

<script>
import mqtt from "mqtt";
//import {WebSocket} from 'ws';

export default {
  data() {
    return {
      serverUrl: 'wss://aneqlcv.iot.gz.baidubce.com:443/mqtt',//wss://oaf17d76.ala.cn-hangzhou.emqxsl.cn:8084/mqtt
      topic: '$iot/client_esp8266/user/ccc',
      message: 'Hello EMQX!',
      connected: false,
      client: null,
      logs: [],
      sendd: {
        mode: 0,
        model: 0,
        wind: 0
      },
      // 新增数据字段
      temperature: null,   // 温度值
      humidity: null,      // 湿度值
      ledStatus: null      // LED状态 (0/1)
    };
  },
  methods: {
    getModeText() {
      return this.sendd.model === 0 ? '制冷' : '制热';
    },
    
    changeMode(Mode) {
      this.sendd.mode = Mode;
      this.sendData();
    },
    
    changeModel(Model) {
      this.sendd.model = Model;
      this.sendData();
    },
    
    changeWind(Wind) {
      this.sendd.wind = Wind;
      this.sendData();
    },
    
    sendData() {
      if (this.client && this.connected) {
        const payload = JSON.stringify(this.sendd);
        this.client.publish(this.topic, payload);
      }
    },
    
    connect() {	
   if (typeof WebSocket === 'undefined' && uni) {
       global
   .WebSocket = uni.connectSocket; // 使用 UniApp 的 WebSocket
     }
	 
	 
      const ctx = this;
      this.addLog('正在连接...');
      this.client = mqtt.connect(this.serverUrl, {
        username: 'thingidp@aneqlcv|client_esp8266|0|MD5',
        password: 'ca74e9cff6de06e99ab0c0a7fcc08dc9',
        clientId: 'uniapp_' + Math.random().toString(16).substr(2, 8),
		protocol:'wss',
		 wsOptions: {
		          rejectUnauthorized: false
		        }
      });

      this.client.on('connect', () => {
        this.connected = true;
        this.addLog('连接成功');
        this.client.subscribe(this.topic, (err) => {
          if (!err) this.addLog(`已订阅主题: ${this.topic}`);
        });
      });

      // 修改消息处理逻辑
      this.client.on('message', (topic, payload) => {
        const msg = payload.toString();
        this.addLog(`收到消息: [${topic}] ${msg}`);
        
        try {
          // 解析JSON数据
          const data = JSON.parse(msg);
          if (data.params) {
            // 更新实时数据
            this.temperature = data.params.temp;
            this.humidity = data.params.humi;
            this.ledStatus = data.params.led;
            
            this.addLog(`数据更新: 温度=${this.temperature}℃ 湿度=${this.humidity}% LED=${this.getLedStatusText(this.ledStatus)}`);
          }
        } catch (e) {
          this.addLog('消息解析失败: ' + e.message);
        }
      });

      this.client.on('error', (err) => {
        this.addLog('错误: ' + err.message);
      });
    },

    disconnect() {
      if (this.client) {
        this.client.end();
        this.connected = false;
        this.addLog('已断开连接');
      }
    },

    sendMessage() {
      if (this.client && this.connected) {
        this.client.publish(this.topic, this.message);
        this.addLog(`发送消息: [${this.topic}] ${this.message}`);
      }
    },

    addLog(log) {
      this.logs.unshift(`[${new Date().toLocaleTimeString()}] ${log}`);
      if (this.logs.length > 20) this.logs.pop();
    },
    
    // LED状态文本转换
    getLedStatusText(status) {
      if (status === 1) return '开启';
      if (status === 0) return '关闭';
      return '未知';
    }
  },
  onUnload() {
    this.disconnect();
  }
};
</script>

<style>
.container {
  padding: 20px;
  background-color: #f8f9fa;
  min-height: 100vh;
}

/* 控制面板样式 */
.control-panel {
  background-color: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  margin-bottom: 20px;
}

.panel-title {
  font-size: 18px;
  font-weight: bold;
  margin-bottom: 15px;
  color: #333;
  display: flex;
  align-items: center;
}

.panel-title:before {
  content: '';
  display: inline-block;
  width: 4px;
  height: 18px;
  background-color: #409eff;
  margin-right: 8px;
  border-radius: 2px;
}

.control-group {
  margin-bottom: 20px;
}

.control-title {
  font-size: 16px;
  color: #666;
  margin-bottom: 10px;
}

.button-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
}

.wind-row {
  justify-content: center;
}

.control-button {
  flex: 1;
  margin: 0 5px;
  padding: 12px 0;
  background-color: #f0f2f5;
  color: #606266;
  border: none;
  border-radius: 6px;
  font-size: 15px;
  transition: all 0.3s;
}

.control-button.active {
  background-color: #409eff;
  color: white;
  transform: translateY(-2px);
  box-shadow: 0 2px 8px rgba(64, 158, 255, 0.3);
}

.current-settings {
  text-align: center;
  padding: 10px;
  background-color: #f0f2f5;
  border-radius: 6px;
  font-size: 14px;
  color: #666;
}

/* 数据面板样式 */
.data-panel {
  background-color: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  margin-bottom: 20px;
}

.data-item {
  display: flex;
  margin-bottom: 15px;
  padding-bottom: 15px;
  border-bottom: 1px solid #f0f2f5;
}

.data-item:last-child {
  margin-bottom: 0;
  padding-bottom: 0;
  border-bottom: none;
}

.data-label {
  color: #666;
  font-size: 15px;
  flex: 1;
}

.data-value {
  color: #409eff;
  font-weight: bold;
  font-size: 15px;
  flex: 1;
  text-align: right;
}

/* 连接状态样式 */
.connection-status {
  text-align: center;
  padding: 10px;
  margin: 10px 0;
  border-radius: 6px;
}

.connection-status text {
  font-size: 14px;
  padding: 5px 10px;
  border-radius: 4px;
}

.connection-status .connected {
  background-color: #f0f9eb;
  color: #67c23a;
}

.connection-status .disconnected {
  background-color: #fef0f0;
  color: #f56c6c;
}

/* 连接设置面板样式 */
.connection-panel {
  background-color: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  margin-bottom: 20px;
}

.input-group input {
  border: 1px solid #dcdfe6;
  padding: 12px 15px;
  margin-bottom: 15px;
  width: 100%;
  border-radius: 6px;
  font-size: 14px;
  transition: border-color 0.3s;
}

.input-group input:focus {
  border-color: #409eff;
  outline: none;
  box-shadow: 0 0 0 2px rgba(64, 158, 255, 0.2);
}

.button-group {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
}

.action-button {
  padding: 12px 20px;
  border: none;
  border-radius: 6px;
  font-size: 14px;
  font-weight: bold;
  color: white;
  margin-bottom: 10px;
  transition: all 0.3s;
  flex: 1;
  margin-right: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.action-button:last-child {
  margin-right: 0;
}

.action-button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.connect-btn {
  background-color: #67c23a;
}

.disconnect-btn {
  background-color: #f56c6c;
}

.send-btn {
  background-color: #409eff;
}

/* 日志面板样式 */
.logs-panel {
  background-color: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
}

.logs-container {
  max-height: 200px;
  overflow-y: auto;
  background-color: #f5f7fa;
  border-radius: 6px;
  padding: 10px;
}

.log-item {
  font-family: monospace;
  font-size: 13px;
  color: #606266;
  line-height: 1.5;
  padding: 4px 0;
  border-bottom: 1px dashed #e4e7ed;
}

.log-item:last-child {
  border-bottom: none;
}

/* 响应式调整 */
@media (max-width: 600px) {
  .button-row {
    flex-wrap: wrap;
  }
  
  .control-button {
    margin-bottom: 10px;
  }
  
  .action-button {
    margin-right: 0;
  }
}
</style>
