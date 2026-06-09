<template>
  <div v-if="!isLoggedIn" class="login-wrapper">
    <el-card class="login-card">
      <h2 style="text-align: center; color: #409EFF;">🐾 {{ isRegister ? '新用户注册' : '宠物系统登录' }}</h2>
      <el-form :model="loginForm" label-width="60px">
        <el-form-item label="账号"><el-input v-model="loginForm.username" placeholder="请输入账号" /></el-form-item>
        <el-form-item label="密码"><el-input v-model="loginForm.password" type="password" show-password placeholder="请输入密码" /></el-form-item>
        <el-form-item v-if="isRegister" label="电话"><el-input v-model="loginForm.phone" placeholder="用于领养回访" /></el-form-item>
        <el-form-item v-if="isRegister" label="地址"><el-input v-model="loginForm.address" placeholder="请填写居住地址" /></el-form-item>
        <el-button type="primary" style="width: 100%" @click="isRegister ? handleRegister() : handleLogin()">
          {{ isRegister ? '立即注册' : '立即进入' }}
        </el-button>
        <div style="text-align: center; margin-top: 15px;">
          <el-button link type="primary" @click="isRegister = !isRegister">
            {{ isRegister ? '已有账号？去登录' : '没有账号？立即注册' }}
          </el-button>
        </div>
      </el-form>
    </el-card>
  </div>

  <div v-else class="main-container">
    <div class="header-wrapper">
      <h1 class="sys-title">🐾 同城宠物寄领养系统</h1>
      <div class="user-info">
        <span class="welcome-text">欢迎：<el-tag size="small">{{ currentUser }}</el-tag></span>
        <span class="role-text">权限：<el-tag size="small" type="success">{{ roleName }}</el-tag></span>
        <el-button link type="danger" style="margin-left: 10px;" @click="handleLogout">退出</el-button>
      </div>
    </div>

    <el-tabs v-model="activeTab" type="border-card" @tab-change="handleTabChange">

      <el-tab-pane label="📊 中控台" name="dashboard" v-if="userRole === 0">
        <el-row :gutter="20">
          <el-col :xs="24" :sm="12" style="margin-bottom: 20px;">
            <el-card shadow="hover" body-style="padding: 10px">
              <template #header><b>🐾 寄养宠物物种分布</b></template>
              <div id="speciesChart" style="height: 300px; width: 100%;"></div>
            </el-card>
          </el-col>
          <el-col :xs="24" :sm="12" style="margin-bottom: 20px;">
            <el-card shadow="hover" body-style="padding: 10px">
              <template #header><b>📈 业务流转状态</b></template>
              <div id="statusChart" style="height: 300px; width: 100%;"></div>
            </el-card>
          </el-col>
        </el-row>
      </el-tab-pane>

      <el-tab-pane label="🏠 寄养管理" name="boarding">
        <div class="search-bar">
          <el-input v-model="searchForm.name" placeholder="搜索昵称..." clearable class="search-input" />
          <el-button type="primary" @click="fetchPets">🔍 搜索</el-button>
          <el-button v-if="userRole === 0" type="success" @click="openAddDialog(0)">新增</el-button>
        </div>

        <div class="table-responsive">
          <el-table :data="petList" border stripe style="width: 100%; min-width: 600px;">
            <el-table-column type="index" label="序号" width="60" align="center" />
            <el-table-column label="照片" width="80" align="center">
              <template #default="scope">
                <el-image v-if="scope.row.imageUrl" style="width: 45px; height: 45px; border-radius: 5px" :src="`${SERVER_IP}${scope.row.imageUrl}`" fit="cover" />
              </template>
            </el-table-column>
            <el-table-column prop="name" label="昵称" align="center" />
            <el-table-column prop="species" label="物种" align="center" />
            <el-table-column label="健康" align="center" width="100">
              <template #default="scope">
                <span v-if="scope.row.isVaccinated === 1">💉</span>
                <span v-if="scope.row.isSterilized === 1">✂️</span>
              </template>
            </el-table-column>
            <el-table-column label="操作" align="center" width="260" fixed="right"> <template #default="scope">
              <el-button type="info" size="small" @click="openTrace(scope.row)" plain>轨迹</el-button>
              <template v-if="userRole === 0">
                <el-button type="primary" size="small" @click="handleEdit(scope.row)">改</el-button>
                <el-button type="warning" size="small" @click="handleConvert(scope.row.id)" plain>转</el-button>
                <el-button type="danger" size="small" @click="handleDelete(scope.row.id)">删</el-button>
              </template>
            </template>
            </el-table-column>
          </el-table>
        </div>
      </el-tab-pane>

      <el-tab-pane label="💖 领养大厅" name="adoption">
        <div style="margin-bottom: 20px; text-align: right;">
          <el-button v-if="userRole === 0 || userRole === 1" type="warning" @click="openAddDialog(1)">
            ✨ 发布领养
          </el-button>
        </div>
        <el-row :gutter="20">
          <el-col :xs="24" :sm="12" :md="8" :lg="6" v-for="pet in petList" :key="pet.id" style="margin-bottom: 20px;">
            <el-card body-style="padding: 0px" shadow="hover" class="pet-card" :class="{ 'is-adopted': pet.status === 2 }">
              <div v-if="pet.status === 2" class="adopted-seal">已领养</div>
              <el-image
                :src="pet.imageUrl ? `${SERVER_IP}${pet.imageUrl}` : 'https://via.placeholder.com/300'"
                style="width: 100%; height: 200px"
                fit="cover"
              />
              <div style="padding: 14px;">
                <h3 style="margin: 0 0 10px 0;">{{ pet.name }}</h3>
                <el-button size="small" @click="openTrace(pet)" style="width: 100%; margin-bottom: 10px;">生命轨迹</el-button>

                <div style="display: flex; gap: 5px;">
                  <el-button v-if="pet.status !== 2" type="primary" style="flex: 1" @click="openContract(pet)">申请领养</el-button>

                  <el-button
                    v-if="userRole === 0"
                    type="danger"
                    plain
                    style="width: 60px"
                    @click="handleDelete(pet.id)"
                  >删除</el-button>
                </div>
              </div>
            </el-card>
          </el-col>
        </el-row>
      </el-tab-pane>

      <el-tab-pane label="📝 审核中心" name="audit" v-if="userRole === 0">
        <div class="table-responsive">
          <el-table :data="auditList" border stripe style="width: 100%; min-width: 600px;">
            <el-table-column label="申请人" prop="applicant" />
            <el-table-column label="宠物" prop="petName" />
            <el-table-column label="签名" align="center" width="120">
              <template #default="scope">
                <el-image
                  v-if="scope.row.signature"
                  :src="scope.row.signature"
                  style="width: 80px; height: 30px; border: 1px solid #dcdfe6; border-radius: 4px; cursor: pointer;"
                  fit="contain"
                  :preview-src-list="[scope.row.signature]"
                  preview-teleported
                />
                <span v-else style="color: #c0c4cc;">—</span>
              </template>
            </el-table-column>
            <el-table-column label="操作" align="center" width="150" fixed="right">
              <template #default="scope">
                <div v-if="scope.row.status === '待审核'">
                  <el-button type="success" size="small" @click="handleAudit(scope.row, '已通过')">✔️</el-button>
                  <el-button type="danger" size="small" @click="handleAudit(scope.row, '已驳回')">❌</el-button>
                </div>
                <el-tag v-else :type="scope.row.status === '已通过' ? 'success' : 'danger'">{{ scope.row.status }}</el-tag>
              </template>
            </el-table-column>
          </el-table>
        </div>
      </el-tab-pane>

    </el-tabs>

    <el-drawer v-model="traceVisible" :title="`📜 ${currentPet.name} 的轨迹溯源`" class="responsive-drawer">
      <div style="padding: 10px;">
        <el-timeline>
          <el-timeline-item v-for="(activity, index) in logList" :key="index" :timestamp="activity.createTime" :type="index === 0 ? 'primary' : 'info'">
            <h4 style="margin: 0 0 8px 0; font-size: 14px;">{{ activity.action }}</h4>
            <p style="color: #666; font-size: 12px; margin:0;">操作人：{{ activity.operator }}</p>
          </el-timeline-item>
        </el-timeline>
        <el-empty v-if="logList.length === 0" description="暂无记录" />
      </div>
    </el-drawer>

    <el-dialog v-model="addDialogVisible" :title="isEdit ? '📝 修改信息' : '🐾 新成员登记'" width="90%" style="max-width: 500px;">
      <el-form :model="newPet" label-width="80px">
        <el-form-item label="类型">
          <el-radio-group v-model="newPet.status">
            <el-radio :label="0">寄养</el-radio>
            <el-radio :label="1">领养</el-radio>
          </el-radio-group>
        </el-form-item>
        <el-form-item label="昵称"><el-input v-model="newPet.name" placeholder="宠物昵称" /></el-form-item>
        <el-form-item label="物种">
          <el-select v-model="newPet.species" style="width: 100%">
            <el-option label="猫" value="猫" /><el-option label="狗" value="狗" /><el-option label="鸟类" value="鸟类" />
          </el-select>
        </el-form-item>
        <el-form-item label="品种"><el-input v-model="newPet.breed" placeholder="布偶、金毛等" /></el-form-item>

        <el-row :gutter="10">
          <el-col :span="12">
            <el-form-item label="性别" label-width="80px">
              <el-select v-model="newPet.gender" style="width: 100%">
                <el-option label="公" value="公" /><el-option label="母" value="母" />
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="年龄" label-width="50px">
              <el-input-number v-model="newPet.age" :min="0" :max="30" style="width: 100%" controls-position="right" />
            </el-form-item>
          </el-col>
        </el-row>

        <el-form-item label="健康">
          <el-checkbox v-model="newPet.isVaccinated" :true-label="1" :false-label="0">已疫苗</el-checkbox>
          <el-checkbox v-model="newPet.isSterilized" :true-label="1" :false-label="0">已绝育</el-checkbox>
        </el-form-item>
        <el-form-item label="照片">
          <el-upload
            class="avatar-uploader"
            :action="`${SERVER_IP}/pets/upload`"
            :show-file-list="false"
            :on-success="handleUploadSuccess"
            :before-upload="beforeUpload"
          >
            <img v-if="newPet.imageUrl" :src="`${SERVER_IP}${newPet.imageUrl}`" class="avatar"  alt=""/>
            <el-icon v-else class="avatar-uploader-icon"><Plus /></el-icon>
          </el-upload>
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="addDialogVisible = false" :disabled="isSubmitting">取 消</el-button>
        <el-button type="primary" :loading="isSubmitting" @click="submitPet">确 定</el-button>
      </template>
    </el-dialog>

    <el-dialog v-model="contractVisible" title="📜 电子协议" width="90%" style="max-width: 650px;" @closed="clearSignature">
      <div style="line-height: 1.6; padding: 10px; background: #f9fafc; border-radius: 8px; font-size: 13px;">
        <h3 style="text-align: center; margin-top: 0;">领养承诺书</h3>

        <div style="background: #eef6ff; padding: 10px; border-radius: 6px; margin-bottom: 12px;">
          <p style="margin: 0 0 4px 0; font-weight: bold; color: #409EFF;">🐾 宠物信息</p>
          <p style="margin: 2px 0;">昵称：<b>{{ currentPet.name }}</b>　物种：<b>{{ currentPet.species }}</b>　品种：<b>{{ currentPet.breed }}</b></p>
          <p style="margin: 2px 0;">性别：<b>{{ currentPet.gender }}</b>　年龄：<b>{{ currentPet.age }}岁</b></p>
          <p style="margin: 2px 0;">
            健康：<b>{{ currentPet.isVaccinated === 1 ? '已疫苗' : '未疫苗' }}</b> / <b>{{ currentPet.isSterilized === 1 ? '已绝育' : '未绝育' }}</b>
          </p>
        </div>

        <div style="background: #fef9e7; padding: 10px; border-radius: 6px; margin-bottom: 12px;">
          <p style="margin: 0 0 4px 0; font-weight: bold; color: #e6a23c;">👤 领养人信息</p>
          <p style="margin: 2px 0;">姓名：<b style="color: #409EFF;">{{ currentUser }}</b></p>
          <p style="margin: 2px 0;">电话：<b>{{ userPhone || '未填写' }}</b></p>
          <p style="margin: 2px 0;">地址：<b>{{ userAddress || '未填写' }}</b></p>
        </div>

        <p>自愿领养 <b>{{ currentPet.name }}</b>，并承诺：</p>
        <ul style="padding-left: 20px;">
          <li>科学喂养，提供安全居住环境。</li>
          <li>适龄绝育，按时疫苗，生病就医。</li>
          <li><b>绝不遗弃</b>，不可抗力主动退回。</li>
          <li>接受平台定期回访。</li>
        </ul>
        <div style="margin-top: 15px;">
          <p style="margin-bottom: 8px; font-weight: bold; color: #333;">✍️ 手写签名：</p>
          <div class="signature-wrapper">
            <canvas
              ref="signCanvas"
              width="500"
              height="150"
              class="signature-canvas"
              @mousedown="startDraw"
              @mousemove="draw"
              @mouseup="stopDraw"
              @mouseleave="stopDraw"
              @touchstart.prevent="startDrawTouch"
              @touchmove.prevent="drawTouch"
              @touchend="stopDraw"
            ></canvas>
          </div>
          <div style="display: flex; justify-content: space-between; align-items: center; margin-top: 6px;">
            <span style="font-size: 12px; color: #999;">请在上方区域用鼠标绘制签名</span>
            <el-button size="small" type="warning" link @click="clearSignature">🗑️ 清除重签</el-button>
          </div>
        </div>
      </div>
      <template #footer>
        <el-button @click="contractVisible = false">取消</el-button>
        <el-button type="primary" :disabled="!hasSignature" @click="submitApply">✍️ 签字提交</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, onMounted, computed, nextTick } from 'vue'
import axios from 'axios'
import { ElMessage, ElMessageBox } from 'element-plus'
import * as echarts from 'echarts'
import { Plus } from '@element-plus/icons-vue'

const isSubmitting = ref(false);
const hasSignature = ref(false);
const signCanvas = ref(null);
const isDrawing = ref(false);
let lastX = 0, lastY = 0;
const isLoggedIn = ref(false); const isRegister = ref(false); const currentUser = ref(''); const userRole = ref(null)
const userPhone = ref(''); const userAddress = ref('')
const loginForm = ref({ username: '', password: '', phone: '', address: '' })
const roleName = computed(() => ({ 0: '管理员', 1: '普通用户' }[userRole.value] || '访客'))
const SERVER_IP = 'http://192.168.43.190:8080'
const activeTab = ref('boarding'); const petList = ref([]); const auditList = ref([]); const logList = ref([])
const addDialogVisible = ref(false); const isEdit = ref(false); const traceVisible = ref(false); const contractVisible = ref(false)
const searchForm = ref({ name: '', species: '' }); const currentPet = ref({})
const initPet = { name: '', species: '猫', breed: '', gender: '公', age: 1, status: 0, imageUrl: '', isVaccinated: 0, isSterilized: 0 }
const newPet = ref({ ...initPet })

const handleLogin = async () => {
  try {
    const res = await axios.post(`${SERVER_IP}/auth/login`, loginForm.value)
    if (res.data.code === 200) {
      isLoggedIn.value = true; currentUser.value = res.data.username; userRole.value = res.data.role
      userPhone.value = res.data.phone || ''; userAddress.value = res.data.address || ''
      localStorage.setItem('petToken', res.data.token); await fetchPets(); if (userRole.value === 0) await fetchAuditList()
    } else { ElMessage.error(res.data.msg) }
  } catch { ElMessage.error('登录异常') }
}

const handleRegister = async () => {
  try {
    const res = await axios.post(`${SERVER_IP}/auth/register`, { ...loginForm.value, role: 1 })
    if (res.data.code === 200) { ElMessage.success('注册成功'); isRegister.value = false }
  } catch { ElMessage.error('注册失败') }
}

const handleLogout = () => { isLoggedIn.value = false; localStorage.removeItem('petToken') }

const fetchPets = async () => {
  const status = activeTab.value === 'adoption' ? 1 : 0
  const res = await axios.get(`${SERVER_IP}/pets`, { params: { ...searchForm.value, status } })
  petList.value = res.data
}

const handleTabChange = async (name) => {
  if (name === 'dashboard') {
    await nextTick(); await initCharts()
  } else {
    await fetchPets(); if (userRole.value === 0) await fetchAuditList()
  }
}

const openTrace = async (pet) => {
  currentPet.value = pet
  const res = await axios.get(`${SERVER_IP}/pets/logs/${pet.id}`)
  logList.value = res.data
  traceVisible.value = true
}

const initCharts = async () => {
  try {
    const res = await axios.get(`${SERVER_IP}/pets`, { params: { status: 0 } })
    const stRes = await axios.get(`${SERVER_IP}/pets/stats/status`)
    const pets = res.data || []

    const speciesCount = {}
    pets.forEach(p => {
      const species = p.species || '未知物种'
      speciesCount[species] = (speciesCount[species] || 0) + 1
    })

    const speciesData = Object.entries(speciesCount).map(([name, value]) => ({ name, value }))

    const sDom = document.getElementById('speciesChart')
    const stDom = document.getElementById('statusChart')
    if (sDom && stDom) {
      const sChart = echarts.init(sDom)
      sChart.setOption({ series: [{ type: 'pie', radius: '50%', data: speciesData }] })
      const stChart = echarts.init(stDom)
      stChart.setOption({ xAxis: { type: 'category', data: stRes.data.map(i => i.name) }, yAxis: { type: 'value' }, series: [{ data: stRes.data.map(i => i.value), type: 'bar' }] })
    }
  } catch { console.error('图表渲染失败') }
}

const openAddDialog = (st) => { isEdit.value = false; newPet.value = { ...initPet, status: st }; addDialogVisible.value = true }
const handleEdit = (row) => { isEdit.value = true; newPet.value = { ...row }; addDialogVisible.value = true }

const submitPet = async () => {
  if (!newPet.value.name) {
    ElMessage.warning('⚠️ 请至少输入宠物昵称！');
    return;
  }

  isSubmitting.value = true;
  newPet.value.operator = currentUser.value;

  // ✅ 只保留这一个 url 定义，并使用 SERVER_IP 变量，不要写死 IP
  const url = isEdit.value
    ? `${SERVER_IP}/pets/update`
    : `${SERVER_IP}/pets/add`;

  try {
    await axios.post(url, newPet.value);
    ElMessage.success(isEdit.value ? '修改成功！' : '🎉 登记成功！');
    addDialogVisible.value = false;
    await fetchPets();
  } catch {
    ElMessage.error("操作失败，请检查网络");
  } finally {
    isSubmitting.value = false;
  }
}

const getCanvasPos = (e) => {
  const canvas = signCanvas.value;
  if (!canvas) return { x: 0, y: 0 };
  const rect = canvas.getBoundingClientRect();
  const scaleX = canvas.width / rect.width;
  const scaleY = canvas.height / rect.height;
  return {
    x: (e.clientX - rect.left) * scaleX,
    y: (e.clientY - rect.top) * scaleY
  };
};

const startDraw = (e) => {
  isDrawing.value = true;
  const pos = getCanvasPos(e);
  lastX = pos.x;
  lastY = pos.y;
};

const draw = (e) => {
  if (!isDrawing.value) return;
  const canvas = signCanvas.value;
  if (!canvas) return;
  const ctx = canvas.getContext('2d');
  const pos = getCanvasPos(e);
  ctx.beginPath();
  ctx.moveTo(lastX, lastY);
  ctx.lineTo(pos.x, pos.y);
  ctx.strokeStyle = '#333';
  ctx.lineWidth = 2;
  ctx.lineCap = 'round';
  ctx.lineJoin = 'round';
  ctx.stroke();
  lastX = pos.x;
  lastY = pos.y;
  hasSignature.value = true;
};

const stopDraw = () => {
  isDrawing.value = false;
};

const startDrawTouch = (e) => {
  const touch = e.touches[0];
  const mouseEvent = new MouseEvent('mousedown', {
    clientX: touch.clientX, clientY: touch.clientY
  });
  startDraw(mouseEvent);
};

const drawTouch = (e) => {
  const touch = e.touches[0];
  const mouseEvent = new MouseEvent('mousemove', {
    clientX: touch.clientX, clientY: touch.clientY
  });
  draw(mouseEvent);
};

const clearSignature = () => {
  const canvas = signCanvas.value;
  if (!canvas) return;
  const ctx = canvas.getContext('2d');
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  hasSignature.value = false;
};

const getSignatureData = () => {
  const canvas = signCanvas.value;
  if (!canvas || !hasSignature.value) return null;
  return canvas.toDataURL('image/png');
};

const openContract = (pet) => {
  currentPet.value = pet;
  contractVisible.value = true;
  setTimeout(() => {
    clearSignature();
  }, 50);
}

const submitApply = async () => {
  const signatureData = getSignatureData();
  if (!signatureData) {
    ElMessage.warning('请先绘制签名');
    return;
  }
  try {
    await axios.post(`${SERVER_IP}/apply/submit`, {
      petId: currentPet.value.id,
      petName: currentPet.value.name,
      applicant: currentUser.value,
      signature: signatureData
    });
    contractVisible.value = false;
    ElMessage.success('📄 申请提交成功，请等待审核！');
  } catch { ElMessage.error("申请提交失败"); }
}

const handleAudit = async (row, status) => {
  try {
    await axios.post(`${SERVER_IP}/apply/audit`, { id: row.id, status: status, petId: row.petId });
    ElMessage.success(`已${status}`);
    await fetchAuditList(); await fetchPets();
  } catch { ElMessage.error("审核操作失败"); }
}

const handleConvert = async (id) => { await axios.post(`${SERVER_IP}/pets/convertToAdoption/${id}`, { operator: currentUser.value }); await fetchPets() }
const handleDelete = async (id) => {
  try {
    // 1. 弹出确认框，防止手抖点错
    await ElMessageBox.confirm(
      '此操作将永久删除该宠物记录，是否继续？',
      '严重警告',
      {
        confirmButtonText: '确定删除',
        cancelButtonText: '取消',
        type: 'warning',
      }
    )

    // 2. 使用 SERVER_IP 变量发送请求
    await axios.delete(`${SERVER_IP}/pets/delete/${id}`)

    // 3. 提示并刷新列表
    ElMessage.success('已成功移除记录！')
    await fetchPets()
  } catch (error) {
    // 如果用户点击取消，不报任何错
    if (error !== 'cancel') {
      ElMessage.error('删除操作失败，请检查网络或后端接口')
    }
  }
}
const fetchAuditList = async () => { const res = await axios.get(`${SERVER_IP}/apply/list`); auditList.value = res.data }

const handleUploadSuccess = (response) => {
  console.log('上传返回路径：', response);
  newPet.value.imageUrl = response;
  ElMessage.success('图片上传成功！');
}
const beforeUpload = (rawFile) => {
  if (rawFile.type !== 'image/jpeg' && rawFile.type !== 'image/png') { ElMessage.error('仅限 JPG/PNG!'); return false }
  else if (rawFile.size / 1024 / 1024 > 5) { ElMessage.error('图片不能超过 5mb!'); return false }
  return true
}

onMounted(async () => {
  if (localStorage.getItem('petToken')) {
    isLoggedIn.value = true; await fetchPets(); if (userRole.value === 0) await fetchAuditList()
  }
})
</script>

<style scoped>
/* 核心容器适配 */
.main-container { padding: 30px; max-width: 1200px; margin: 0 auto; }
.header-wrapper { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }
.sys-title { color: #409EFF; margin: 0; font-size: 24px; }

/* 登录页适配 */
.login-wrapper { height: 100vh; display: flex; justify-content: center; align-items: center; background: #f0f2f5; padding: 15px; }
.login-card { width: 100%; max-width: 380px; border-radius: 12px; }

/* 表格横向滚动适配（防止手机端表格挤成一团） */
.table-responsive { width: 100%; overflow-x: auto; }

/* 搜索栏适配 */
.search-bar { display: flex; gap: 10px; margin-bottom: 15px; flex-wrap: wrap; }
.search-input { width: 200px; }

/* 宠物卡片 */
.pet-card { transition: transform 0.3s; border-radius: 10px; position: relative; }
.pet-card:hover { transform: translateY(-5px); }
.is-adopted { filter: grayscale(0.6); opacity: 0.8; }
.adopted-seal { position: absolute; top: 10px; right: 10px; z-index: 10; border: 3px solid #f56c6c; color: #f56c6c; padding: 2px 8px; font-weight: bold; border-radius: 5px; transform: rotate(15deg); background: rgba(255, 255, 255, 0.9); font-size: 12px; }

/* 上传组件 */
.avatar-uploader { border: 1px dashed #d9d9d9; border-radius: 6px; cursor: pointer; position: relative; overflow: hidden; width: 100px; height: 100px; transition: border-color 0.3s; }
.avatar-uploader:hover { border-color: #409EFF; }
.avatar-uploader-icon { font-size: 24px; color: #8c939d; width: 100px; height: 100px; text-align: center; display: flex; justify-content: center; align-items: center; }
.avatar { width: 100px; height: 100px; display: block; object-fit: cover; }

/* 签名画布 */
.signature-wrapper { border: 2px dashed #dcdfe6; border-radius: 6px; overflow: hidden; background: #fff; }
.signature-canvas { display: block; width: 100%; cursor: crosshair; }

/* 抽屉宽度兜底 */
.responsive-drawer { width: 350px !important; }

/* 📱 手机端专用媒体查询 */
@media screen and (max-width: 768px) {
  .main-container { padding: 10px; }

  /* 头部标题换行 */
  .header-wrapper { flex-direction: column; align-items: flex-start; gap: 10px; }
  .sys-title { font-size: 20px; }

  /* 搜索框在手机上占满宽度 */
  .search-input { width: 100%; flex: 1 1 100%; }

  /* 抽屉在手机上占大半个屏幕 */
  .responsive-drawer { width: 85% !important; }
}
</style>
