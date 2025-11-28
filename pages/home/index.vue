<template>
	<view class="container">
		<view class="content">
			<text class="title">主页</text>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				
			}
		},
		onLoad() {
			
		},
		methods: {
			
		}
	}
</script>

<style lang="scss">
	.container {
		width: 100%;
		min-height: 100vh;
		background-color: #F8F8F8;
	}
	
	.content {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		padding: 20rpx;
	}
	
	.title {
		font-size: 36rpx;
		color: #333;
		margin-top: 100rpx;
	}
</style>
