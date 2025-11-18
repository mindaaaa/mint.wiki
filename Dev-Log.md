```ts
import { ComponentType } from 'react';
import { useWindowStore } from '@/store/windowStore';
import { WindowApplication } from '@/types/window';
import { TerminalApp } from '@/components/terminal/TerminalApp';

export interface GuiEvent {
	status: number;
	type: 'WINDOW_CREATE' | 'WINDOW_UPDATE' | 'WINDOW_CLOSE' | 'SYSTEM_SHUTDOWN';
	data: {
		windowId?: string;
		title?: string;
		x?: number;
		y?: number;
		width?: number;
		height?: number;
		zIndex?: number;
		username?: string;
		timestamp?: number;
	};
}

/**
 * WINDOW_CREATE 이벤트에 필요한 데이터 타입
 */
interface WindowCreateData {
	windowId: string;
	title: string;
	x: number;
	y: number;
	width: number;
	height: number;
	zIndex: number;
}

/**
 * WINDOW_UPDATE 이벤트의 위치 업데이트 데이터 타입
 */
interface PositionUpdateData {
	windowId: string;
	x: number;
	y: number;
}

/**
 * WINDOW_UPDATE 이벤트의 크기 업데이트 데이터 타입
 */
interface SizeUpdateData {
	windowId: string;
	width: number;
	height: number;
}

/**
 * title 기반으로 React Component를 동적으로 생성하여 반환하는 함수
 * @param title 윈도우 제목
 * @returns 해당하는 React Component
 */
const getContentComponent = (title: string): ComponentType<WindowApplication> => {
	const titleLowerCase = title.toLowerCase();
	const componentMap: Record<string, ComponentType<WindowApplication>> = {
		terminal: TerminalApp,
	};

	return componentMap[titleLowerCase] || TerminalApp;
};

/**
 * SSE에서 받은 GUI 이벤트를 처리해 windowStore를 업데이트하는 함수
 * @param event SSE에서 받은 GUI 이벤트
 */
export function handleGuiEvent(event: GuiEvent): void {
	const { createWindow, closeWindow, focusWindow, moveWindow, resizeWindow } = useWindowStore.getState();

	switch (event.type) {
		case 'WINDOW_CREATE': {
			const data = event.data;
			if (!isValidCreateData(data)) {
				console.error('WINDOW_CREATE 이벤트 데이터 부족', event.data);
				return;
			}

			const { windowId, title, x, y, width, height, zIndex } = data;
			const contentComponent = getContentComponent(title);

			createWindow(windowId, title, x, y, contentComponent, width, height, zIndex);
			break;
		}

		case 'WINDOW_UPDATE': {
			const data = event.data;
			if (!data.windowId) {
				console.error('WINDOW_UPDATE 이벤트 데이터 부족', event.data);
				return;
			}

			if (isPositionUpdate(data)) {
				moveWindow(data.windowId, data.x, data.y);
			}
			if (isSizeUpdate(data)) {
				resizeWindow(data.windowId, data.width, data.height);
			}
			if (isZIndexUpdate(data)) {
				focusWindow(data.windowId);
			}
			break;
		}

		case 'WINDOW_CLOSE': {
			const { windowId } = event.data;

			if (!windowId) {
				console.error('WINDOW_CLOSE 이벤트 데이터 부족', event.data);
				return;
			}

			closeWindow(windowId);
			break;
		}

		case 'SYSTEM_SHUTDOWN': {
			const { username, timestamp } = event.data;
			console.log(`[${timestamp}] ${username}님이 시스템을 종료했습니다.`);

			const { windows } = useWindowStore.getState();
			windows.forEach((window) => closeWindow(window.id));
			break;
		}

		default: {
			console.warn('알 수 없는 GUI 이벤트 타입', event.type);
			break;
		}
	}
}

/**
 * WINDOW_CREATE 이벤트 데이터 유효성 검사 타입 가드
 */
const isValidCreateData = (data: GuiEvent['data']): data is WindowCreateData => {
	const { windowId, title, x, y, width, height, zIndex } = data;
	return (
		Boolean(windowId) &&
		Boolean(title) &&
		x !== undefined &&
		y !== undefined &&
		width !== undefined &&
		height !== undefined &&
		zIndex !== undefined
	);
};

/**
 * 위치 업데이트 데이터 유효성 검사 타입 가드
 */
const isPositionUpdate = (data: GuiEvent['data']): data is PositionUpdateData => {
	return Boolean(data.windowId) && data.x !== undefined && data.y !== undefined;
};

/**
 * 크기 업데이트 데이터 유효성 검사 타입 가드
 */
const isSizeUpdate = (data: GuiEvent['data']): data is SizeUpdateData => {
	return Boolean(data.windowId) && data.width !== undefined && data.height !== undefined;
};

/**
 * zIndex 업데이트 데이터 유효성 검사
 */
const isZIndexUpdate = (data: GuiEvent['data']): boolean => {
	return Boolean(data.windowId) && data.zIndex !== undefined;
};
```